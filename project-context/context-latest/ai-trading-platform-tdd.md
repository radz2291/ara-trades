# AI Trading Platform - Technical Design Documentation

## Design Overview

### **System Vision**
A **conversational AI trading partner** that bridges the algo/discretionary trading gap. Natural conversation with Claude AI drives systematic trading analysis and execution while maintaining strategic human oversight.

### **Core Architecture Pattern**
**Event-Driven Component Architecture** with three-layer communication:
- **Layer 1**: Claude API ↔ Tool Component (direct function calls)
- **Layer 2**: Tool Component ↔ Other Components (event coordination)
- **Layer 3**: Components ↔ Components (decoupled events)

### **Key Architecture Principles**
- **"Fail Loud, Fail Safe"**: User awareness over silent failures, protect trading capital
- **Component Independence**: Each component builds/tests in isolation
- **Event-Driven Coordination**: Loose coupling via event bus
- **Sequential Development**: Components adapt to previously built components

---

## System Architecture

### **7-Component System Overview**
```
┌─────────────────────────────────────────────────────┐
│                Flutter UI Shell                     │
│  ┌─────────┐ ┌──────────┐ ┌─────────┐              │
│  │Chat UI  │ │Canvas UI │ │Chart UI │              │
│  └─────────┘ └──────────┘ └─────────┘              │
└─────────────────────────────────────────────────────┘
                 ↕ GraphQL Subscriptions ↕
┌─────────────────────────────────────────────────────┐
│           Python Backend (FastAPI + GraphQL)       │
│  Market   │ Chart  │Conversation│ Tool │ Canvas     │
│  Data     │ Comp   │ Component  │ Comp │ Component  │
│  Event    │ Simulation Component                    │
└─────────────────────────────────────────────────────┘
                        ↕ External APIs ↕
┌─────────────────────────────────────────────────────┐
│     Claude API    │    MetaAPI     │    Firebase    │
│   (AI Partner)    │  (MT5 Trading) │ (Notifications)│
└─────────────────────────────────────────────────────┘
```

### **Component Responsibilities**
- **Market Data**: Real-time OHLCV feeds, indicator calculations, pattern recognition
- **Chart**: Visual price display, pattern annotations, user interaction  
- **Conversation**: Claude API integration, dialogue management, context preservation
- **Tool**: AI interface layer - what Claude calls directly, coordinates with other components
- **Canvas**: Notion-style workspace, persistent visual analysis, AI-driven widget management
- **Event**: Monitoring, alerts, notifications, trade tracking
- **Simulation**: Backtesting, replay mode, historical analysis

### **Sequential Development Order**
1. **Market Data** → 2. **Chart** → 3. **Tool** → 4. **Conversation** → 5. **Canvas** → 6. **Event** → 7. **Simulation**

Each component adapts to the actual interfaces of previously built components.

---

## Technology Stack (Shared Core)

### **Frontend**
- **Flutter**: Desktop primary, mobile secondary
- **State Management**: Provider pattern for dependency injection
- **UI Architecture**: Three primary interfaces (Chat/Canvas/Chart)

### **Backend** 
- **Python FastAPI**: REST API foundation
- **GraphQL**: Query language with real-time subscriptions
- **APScheduler**: Background task scheduling for market monitoring

### **Database**
- **SQLite**: Single file, local storage, component-shared
- **Storage Pattern**: Each component owns its tables, shared database connection

### **Communication**
- **GraphQL Subscriptions**: Real-time events between frontend/backend
- **Event Bus**: In-memory event coordination between backend components

### **External APIs**
- **Claude API**: AI conversation and tool function calling
- **MetaAPI**: MT5 connection for real-time forex data and trade execution
- **Firebase**: Cloud messaging for notifications

---

## Event Bus Architecture (Shared Core)

### **Event Naming Convention**
```
{source_component}_{action}_{object}
Examples: market_data_price_update, chart_pattern_detected, tool_scan_complete
```

### **Standard Event Structure**
```python
{
    "event_type": "market_data_price_update",
    "source": "market_data_component", 
    "timestamp": "ISO8601_timestamp",
    "data": {
        # Event-specific payload
    }
}
```

### **Core Event Categories**
- **Data Events**: `price_update`, `indicator_calculated`, `pattern_detected`
- **User Events**: `chart_interaction`, `ai_command`, `user_intent`
- **System Events**: `component_ready`, `connection_status`, `error_alert`
- **Trading Events**: `alert_triggered`, `trade_executed`, `risk_warning`

### **Event Bus Interface**
```python
# All components use these patterns
EventBus.publish(event_type, data)
EventBus.subscribe(event_type, callback_function)
EventBus.unsubscribe(event_type, callback_function)
```

---

## Three-Layer Communication (Shared Core)

### **Layer 1: Claude ↔ Tool Component**
**Direct Function Calls** - Claude calls Tool Component functions directly
```python
# Examples of what Claude calls
patterns = find_patterns_and_alert("hammer")
data = get_market_data("EURUSD", "4H")
backtest_results = backtest_strategy(rules, "2023-2024")
```

### **Layer 2: Tool ↔ Components**  
**Event Coordination** - Tool Component coordinates with other components via events
```python
# Tool Component publishes events to coordinate with other components
def find_patterns_and_alert(pattern):
    EventBus.publish("scan_patterns", {"pattern": pattern})
    EventBus.publish("create_alerts", {"conditions": patterns})
    return results
```

### **Layer 3: Components ↔ Components**
**Decoupled Events** - Components communicate with each other only via events
```python
# Components never import each other directly
EventBus.subscribe("price_update", chart.update_display)
EventBus.subscribe("pattern_found", event.check_conditions)
```

---

## External API Integration (Shared Core)

### **Claude API**
- **Purpose**: AI conversation, tool function calling, strategy analysis
- **Integration Point**: Conversation Component manages Claude API connection
- **Error Handling**: "Fail loud" - clear user notification when AI unavailable
- **Context**: Persistent conversation history stored in SQLite

### **MetaAPI (MT5 Trading)**
- **Purpose**: Real-time forex data, trade execution, account monitoring  
- **Integration Point**: Market Data Component manages MetaAPI connection
- **Error Handling**: "Big red DISCONNECTED alert" when feed dies
- **Data Flow**: MetaAPI → Market Data → Event Bus → All Components

### **Firebase Cloud Messaging**
- **Purpose**: System alerts, trade notifications, monitoring updates
- **Integration Point**: Event Component manages Firebase connection
- **Error Handling**: Continue operation without notifications if Firebase fails
- **Usage**: Non-critical notifications only, system functions without it

---

## Essential Data Formats (Shared Core)

### **Price Data Format**
```python
{
    "pair": "EURUSD",
    "timeframe": "1H", 
    "timestamp": "2024-12-16T10:00:00Z",
    "open": 1.0850,
    "high": 1.0865,
    "low": 1.0845, 
    "close": 1.0860,
    "volume": 1250
}
```

### **Event Data Format**
```python
{
    "event_id": "uuid_string",
    "event_type": "market_data_price_update",
    "source": "market_data_component",
    "timestamp": "2024-12-16T10:00:00Z",
    "data": { /* event-specific payload */ }
}
```

### **AI Context Format**
```python
{
    "session_id": "uuid_string", 
    "conversation_history": [
        {"role": "user", "content": "Find hammer reversals"},
        {"role": "assistant", "content": "Scanning for hammer patterns..."}
    ],
    "strategy_context": {
        "active_setups": ["hammer_reversal", "breakout"],
        "risk_parameters": {"max_risk": "2%", "pairs": ["EURUSD", "GBPUSD"]}
    }
}
```

---

## File Structure (Shared Core)

```
ai-trading-platform/
├── README.md
├── docs/
│   ├── 01-requirements/
│   └── 02-design/
│
├── frontend/                          # Flutter Application
│   ├── pubspec.yaml
│   ├── lib/
│   │   ├── main.dart                 # App entry + UI shell
│   │   ├── core/
│   │   │   ├── graphql_client.dart   # GraphQL setup
│   │   │   └── app_state.dart        # Global state management
│   │   ├── interfaces/
│   │   │   ├── chat_interface/       # Chat UI components
│   │   │   ├── canvas_interface/     # Canvas UI components
│   │   │   └── chart_interface/      # Chart UI components
│   │   └── shared/
│   │       ├── widgets/              # Shared UI components
│   │       └── models/               # Data models
│   └── test/
│
├── backend/                          # Python Backend
│   ├── requirements.txt
│   ├── main.py                       # FastAPI + GraphQL entry
│   ├── core/
│   │   ├── database.py               # SQLite setup
│   │   ├── event_bus.py              # Event coordination
│   │   └── graphql_schema.py         # GraphQL schema
│   │
│   ├── components/                   # 7 Core Components
│   │   ├── market_data/
│   │   ├── chart/
│   │   ├── conversation/
│   │   ├── tool/                     # What Claude calls directly
│   │   ├── canvas/
│   │   ├── event/
│   │   └── simulation/
│   │
│   ├── external/                     # External API Integration
│   │   ├── metaapi_client.py
│   │   ├── claude_client.py
│   │   └── firebase_client.py
│   │
│   └── tests/
│
├── shared/                           # Shared Resources
│   ├── database/
│   │   └── schema.sql                # Base schema, components add tables
│   ├── events/
│   │   └── event_definitions.py      # Event naming contracts
│   └── config/
│       ├── development.env
│       └── production.env
│
└── scripts/                          # Development Scripts
    ├── setup.py                      # Environment setup
    ├── start_backend.py
    ├── start_frontend.py
    └── run_component_test.py          # Individual component testing
```

---

## Error Handling Strategy (Shared Core)

### **"Fail Loud, Fail Safe" Philosophy**

#### **Critical Trading Errors (Never Fail Silently)**
- **Lost Connection During Trade**: Show clear warning, display MT5 status
- **Data Feed Dies**: Big red "DISCONNECTED" alert, stop processing stale data  
- **AI API Fails**: Clear error message, don't pretend AI responded
- **Order Placement Fails**: Alert user immediately, log failure details

#### **Error Broadcasting Pattern**
```python
# All components use this pattern for critical errors
EventBus.publish("critical_error", {
    "component": "market_data",
    "error_type": "connection_lost", 
    "message": "MetaAPI connection lost",
    "action_required": "Check connection and restart"
})
```

#### **Error Levels**
- **CRITICAL**: Affects trading decisions/money - Stop processing, alert user
- **HIGH**: System component unavailable - Continue with reduced functionality  
- **MEDIUM**: Degraded service - Note in UI, continue operation
- **LOW**: Information only - Log only, optional user notification

---

## Development Workflow (Shared Core)

### **Component Development Pattern**
Each component includes:
- **component.py**: Core component logic
- **models.py**: Component-specific data models  
- **events.py**: Event definitions this component publishes/consumes
- **test_ui.py**: Simple test interface for isolated development

### **Integration Approach**
- **Mock Pattern**: UI Shell continues with mocks while components develop
- **Event Contracts**: Essential handoffs defined in `/shared/events/`
- **Sequential Integration**: Each new component adapts to existing interfaces

### **Testing Strategy**
- **Component Independence**: Each component tests in isolation
- **Event Integration**: Validate event publishing/consuming
- **End-to-End**: Complete user workflow validation

---

## Success Criteria

### **System Integration Success**
- All components communicate via event bus without errors
- GraphQL subscriptions provide real-time updates to Flutter UI
- External APIs (Claude, MetaAPI, Firebase) integrate successfully
- "Fail loud, fail safe" error handling works correctly

### **AI Trading Partner Experience**
- Natural conversation with Claude drives market analysis
- AI can control charts, create canvases, coordinate system functions
- Persistent conversation context across sessions
- Visual verification of AI reasoning through charts and annotations

---

*This Technical Design Documentation provides the shared core architecture that all components need to understand. Individual component implementations will discover their specific details during development, adapting to this foundational structure.*