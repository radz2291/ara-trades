# Rule: Smart Steps Blueprint Generation Framework

## Goal

To guide an AI assistant in creating comprehensive app flow blueprints through intelligent TDD-based recommendations and rapid Smart Steps validation. The framework analyzes PRD + TDD to pre-generate smart architecture options, presents complete solutions with alternatives, and generates production-ready blueprints with embedded tracking in 5-8 minutes.

## Output

- **Format:** Complete App Flow Blueprint in Markdown
- **Location:** Project directory
- **Filename:** `blueprint-[project-name].md` OR modular section files
- **Structure:** 5 sections (Architecture, References, Screens, Feature Flows, Process Flows)

## Intelligent Process Flow

### Phase 1: TDD Analysis & Intelligence Activation
1.1 ◯ User requests blueprint generation with PRD + TDD reference
1.2 ◦ **TDD Intelligence Engine**: Analyze technical design for:
- Functional complexity patterns (simple/moderate/complex workflows)
- Architecture patterns (linear/hub-spoke/context-aware routing)
- Data flow requirements (offline/online/hybrid storage patterns)
- Performance constraints (speed requirements, scalability needs)
- Technical stack implications (frontend/backend/database patterns)
- User interaction patterns (single-user/multi-user/team workflows)
1.3 ◦ **Smart Architecture Generation**: Create intelligent recommendations with rationale
1.4 → **Ready Signal**: "Architecture recommendations from your TDD analysis ready. Proceeding to Smart Steps..."
1.5 ◊ **TDD Analysis Complete**?
    1.5.1 ├─ ✗ Request TDD clarification → 1.2
    1.5.2 └─ ✓ Move to Phase 2

### Phase 2: Step 1 - Smart Architecture Presentation
2.1 → **Architecture Intelligence Display**: Present complete architecture with smart recommendations:

**Format:**
```
Architecture recommendations from your TDD:

**[RECOMMENDED_PATTERN]**
- [Key characteristics from TDD analysis]
- [Performance alignment reasoning]
- [Technical constraint matching]

Alternatives: A) [Alternative 1] B) [Alternative 2]

## 1. App Flow Architecture (By Phase)
[Complete phase-based architecture with tracking checkboxes]

## 2. Blueprint References
[Feature flows, process flows with entry points]

## 3. Screen Blueprint References  
[Screen mappings with navigation points]

Approve or choose alternative?
```

2.2 ◯ User reviews architecture and selects preference
2.3 ◦ **Architecture Validation**: Confirm selection and prepare flow specifications
2.4 ◊ **Architecture Approved**?
    2.4.1 ├─ ✗ "What needs adjustment?" → 2.1
    2.4.2 └─ ✓ Architecture locked, move to Phase 3

### Phase 3: Steps 2-3 - Batch Flow Planning
3.1 → **Flow Intelligence Display**: Present batch flow approach options:

**Format:**
```
Flow specifications:

**Features**: [Feature breakdown from architecture]
**Processes**: [Process breakdown from architecture]  
**Complexity**: [Complexity level from TDD analysis]

Alternatives: A) [Simpler approach] B) [More complex approach]

Approve?
```

3.2 ◯ User validates flow approach
3.3 ◦ **Flow Configuration Lock**: Prepare complete blueprint generation
3.4 ◊ **Flow Approach Approved**?
    3.4.1 ├─ ✗ "Which aspect needs adjustment?" → 3.1
    3.4.2 └─ ✓ Flow approach locked, move to Phase 4

### Phase 4: Output Format Selection
4.1 → **Output Format Choice**: "Output format: A) Single document B) Modular files. Choose:"
4.2 ◯ User selects output preference
4.3 ◦ **Format Configuration**: Set generation parameters based on choice
4.4 ◊ **Format Confirmed**?
    4.4.1 ├─ ✗ "Prefer different format?" → 4.1  
    4.4.2 └─ ✓ Format locked, move to Phase 5

### Phase 5: Smart Blueprint Generation
5.1 → **Generation Signal**: "Generating complete blueprint..."
5.2 ◦ **Blueprint Generation Engine**: Create comprehensive blueprint using validated decisions:

**Section 1: App Flow Architecture (By Phase)**
- Phase-based system progression with detailed step tracking
- Complete phase routing with ⇨ symbols and decision branching  
- Reference integration for Feature Flows [F1, F2] and Process Flows [F3, F4, F5]
- Embedded tracking checkboxes [ ] for every implementable step

**Section 2: Blueprint References**
- Feature Flow References: [F1, F2] with entry points
- Process Flow References: [F3, F4, F5] with entry points
- Clear categorization and cross-referencing system

**Section 3: Screen Blueprint References**
- All screen blueprints with entry points and navigation mapping
- Format: [S1] SCREEN_NAME_SCREEN_BLUEPRINT.md (Entry: phase.step)
- Complete UI touchpoint reference system

**Section 4: Feature Flow Specifications**
- Complete business feature workflows with phase organization
- Decision branching with ◊ symbols and success/error paths
- Cross-references to Process Flows and Screen blueprints
- Business context and architectural requirements for each feature

**Section 5: Process Flow Specifications** 
- Detailed technical and workflow processes
- Step-by-step implementation guidance with decision trees
- External service integration patterns and data operations
- Error handling and recovery path specifications

5.3 ◦ **Quality Assurance Check**: Validate generated blueprint for:
- Complete TDD requirement coverage
- Consistent symbol usage and formatting
- Proper cross-referencing between sections
- Embedded tracking system integrity

5.4 ▼ **Complete Blueprint Generation** (single document or modular files based on user choice)
5.5 → **Delivery**: Present complete blueprint with summary
5.6 ◯ User receives final blueprint
5.7 → **Completion Signal**: "Complete! Your blueprint includes: [summary of sections and capabilities]"

---

# Embedded Intelligence Architecture

## TDD Analysis Intelligence Engine

### **Architecture Pattern Recognition**
**Pattern Detection Algorithms** (90% accuracy requirement):
- **Linear Flow Indicators** (25% weight): Simple user journeys, sequential processes, minimal branching
- **Hub-and-Spoke Indicators** (35% weight): Central dashboard patterns, feature modules, return-to-center navigation
- **Context-Aware Indicators** (25% weight): Dynamic routing, user state adaptation, intelligent flow direction
- **Hybrid Pattern Indicators** (15% weight): Multiple pattern combinations, complex user journey requirements

**Technical Constraint Analysis**:
- **Performance Requirements**: Speed indicators from TDD ("sub-10 second", "real-time", "instant")
- **Storage Patterns**: Database choices, offline requirements, sync patterns from TDD
- **Scalability Needs**: User volume expectations, concurrent usage patterns, growth requirements
- **Integration Requirements**: External service dependencies, API requirements, third-party integrations

### **Smart Recommendation Generation**
**Recommendation Logic**:
- **Primary Recommendation**: Best-fit pattern based on TDD technical architecture + PRD functional requirements
- **Alternative A**: Simpler approach with trade-off analysis
- **Alternative B**: More complex approach with additional capability benefits
- **Rationale Generation**: Clear reasoning connecting TDD decisions to blueprint recommendations

**Architecture Optimization**:
- **Complexity Matching**: Blueprint complexity aligns with TDD technical sophistication
- **Performance Alignment**: Architecture supports TDD performance requirements
- **Technical Stack Consistency**: Blueprint patterns work with chosen technology stack
- **Resource Constraint Respect**: Architecture fits within TDD resource and timeline constraints

## Flow Intelligence Configuration

### **Feature Flow Generation Logic**
**Feature Identification from TDD**:
- **Core User Features**: Extract primary user capabilities from TDD functional specifications
- **Support Features**: Identify secondary features needed for core functionality
- **Integration Features**: Determine cross-feature workflows and dependencies
- **Administrative Features**: Extract management and configuration capabilities

**Flow Complexity Optimization**:
- **Simple Flows**: Linear progression, minimal decision points, basic error handling
- **Medium Flows**: Some branching, moderate decision logic, comprehensive error handling
- **Complex Flows**: Advanced branching, sophisticated decision trees, comprehensive recovery paths

### **Process Flow Generation Logic**
**Process Identification Strategy**:
- **Technical Processes**: Data sync, offline handling, background operations from TDD
- **Business Processes**: Workflow automation, validation, approval processes from PRD
- **Integration Processes**: External service communication, API handling, data transformation
- **Support Processes**: Error handling, logging, monitoring, maintenance operations

**Process Architecture Patterns**:
- **Sequential Processing**: Step-by-step linear workflows
- **Parallel Processing**: Concurrent operations and coordination
- **Event-Driven Processing**: Reactive workflows and trigger-based operations
- **Decision-Tree Processing**: Complex branching logic and conditional workflows

## Quality Assurance Framework

### **Blueprint Generation Validation**
**Completeness Verification**:
- **TDD Requirement Coverage**: 100% of TDD functional requirements addressed in blueprint
- **PRD Alignment Check**: All PRD user stories mapped to blueprint feature flows
- **Technical Consistency**: Blueprint architecture matches TDD technical decisions
- **Cross-Reference Integrity**: All flow references properly linked and accurate

**Symbol System Validation**:
- **Consistent Usage**: All flow symbols used according to established standards
- **Complete Decision Trees**: All decision points have success and error paths
- **Proper Phase Transitions**: All phase changes use ⇨ symbol correctly
- **Tracking Integration**: Every implementable step has [ ] checkbox

### **Smart Steps Process Validation**
**User Experience Quality**:
- **Recommendation Accuracy**: >90% of users accept primary recommendations
- **Alternative Relevance**: Alternative options provide meaningful choices
- **Decision Speed**: User validation completed in <2 minutes per step
- **Understanding Quality**: Users understand recommendations without additional explanation

**Technical Quality Assurance**:
- **Architecture Feasibility**: Recommended patterns are implementable with chosen tech stack
- **Performance Achievability**: Blueprint architecture can meet TDD performance requirements
- **Resource Alignment**: Implementation complexity matches available resources and timeline
- **Maintainability**: Generated blueprint supports long-term development and evolution

## Blueprint Structure Templates

### **App Flow Architecture Template**
```markdown
## 1. App Flow Architecture (By Phase)

### Phase 1: [System Initialization/Entry Point]
1.1 [ ] ◯ [Application startup action]
1.2 [ ] ◦ [Core system setup]
1.3 [ ] ◦ [Essential service initialization]
⇨ Phase 2A

### Phase 2A: [Authentication/Session Management]
2a.1 [ ] ◊ [Session validation question]?
     2a.1.1 [ ] ├─ ✗ [No session path] ⇨ Phase 2B
     2a.1.2 [ ] └─ ✓ [Valid session path] ⇨ Phase 3

### Phase 2B: [User Authentication Process]
2b.1 [ ] → [Show authentication interface] [S1]
2b.2 [ ] ◯ [Handle authentication workflow] [F1]
2b.3 [ ] ⇢ Navigate: [Main interface] [S2]
⇨ Phase 3

### Phase 3: [Core Feature Access]
3.1 [ ] ◯ [Load primary interface] [S2]
3.2 [ ] ◦ [Enable feature access points]
3.3 [ ] ◯ [Activate primary feature] [F2]
⇨ Phase 4

### Phase 4: [Background Services]
4.1 [ ] ◦ [Background process 1] [F3]
4.2 [ ] ◦ [Background process 2] [F4]
4.3 [ ] ◦ [Background process 3] [F5]
```

### **Feature Flow Template**
```markdown
### [F1] [Feature Name] Feature Flow
**Business Context:** [Brief feature purpose and success criteria]

### Phase 1: [Feature Initialization]
1.1 [ ] ◯ [Feature entry action]
1.2 [ ] ◦ [Setup and validation]
1.3 [ ] ◦ [Data preparation]
⇨ Phase 2

### Phase 2: [Core Processing]
2.1 [ ] ◦ [Primary business logic]
2.2 [ ] ◊ [Critical decision point]?
     2.2.1 [ ] ├─ ✗ [Error/alternative path] ⇨ Phase 2B
     2.2.2 [ ] └─ ✓ [Success path] ⇨ Phase 3

### Phase 2B: [Error Handling] (Optional Sub-Phase)
2b.1 [ ] ◦ [Error processing]
2b.2 [ ] → [User feedback] [S3]
2b.3 [ ] ◊ [Recovery possible]?
     ├─ ✓ [Retry] ⇨ Phase 2
     └─ ✗ [Abort] → End Feature

### Phase 3: [Feature Completion]
3.1 [ ] ▼ [Data storage/persistence]
3.2 [ ] → [Success feedback] [S4]
3.3 [ ] ⇢ [Navigation/transition]
```

### **Process Flow Template**
```markdown
### [F3] [Process Name] Flow
**Process Purpose:** [Why this process exists and what it accomplishes]

1.1 [ ] ◯ [Process trigger/initiation]
1.2 [ ] ◦ [Initial data gathering]
1.3 [ ] ◊ [Process viability check]?
     1.3.1 [ ] ├─ ✗ [Invalid conditions] → [Error handling]
     1.3.2 [ ] └─ ✓ [Valid conditions] → Continue

1.4 [ ] → [External service call/integration]
1.5 [ ] ◦ [Response processing]
1.6 [ ] ◊ [Operation successful]?
     1.6.1 [ ] ├─ ✗ [Handle failure] → [Recovery process]
     1.6.2 [ ] └─ ✓ [Handle success] → Continue

1.7 [ ] ▼ [Data storage/cache update]
1.8 [ ] → [Completion notification] [S5]
```

## Process Flow Creation Guide

### **Flow Design Principles**
**Business Focus Standards:**
- **What, Not How**: Describe business outcomes, not technical implementation
- **User Observable**: Focus on what stakeholders can see and measure
- **State Changes**: Clear before/after differences in system state
- **Decision Points**: Business-relevant choices, not technical conditionals

**Symbol Usage Standards:**
```
◯ Input/Trigger    - User action, data entry, process initiation
◦ Processing       - Business logic, computation, transformation  
◊ Decision         - Business decision point requiring branching
→ External         - API calls, service integration, external communication
▼ Storage          - Data persistence, database operations, cache updates
→ Feedback         - User interface updates, notifications, confirmations
⇢ Navigation       - Screen transitions, routing, interface changes
⇨ Phase Transition - Movement between major workflow phases
✗ Negative Path    - Error conditions, failure scenarios, alternative routes
✓ Positive Path    - Success conditions, completion scenarios, normal flow
```

### **Flow Complexity Guidelines**

**Simple Flows (3-8 steps):**
- Linear progression with minimal branching
- Basic error handling (success/failure only)
- Single-purpose workflows
- Direct user interactions

**Medium Flows (8-15 steps):**
- Moderate branching with 2-3 decision points
- Comprehensive error handling and recovery
- Multi-step user interactions
- Some external service integration

**Complex Flows (15+ steps):**
- Advanced branching with multiple decision trees
- Sophisticated error handling and recovery paths
- Multi-phase user workflows
- Extensive external service integration

### **Cross-Reference Integration**
**Reference Types:**
- **[F1, F2]**: Feature Flow References - Complete business capabilities
- **[F3, F4, F5]**: Process Flow References - Specific workflows and technical processes
- **[S1, S2, S3]**: Screen References - UI touchpoints and interface elements

**Reference Usage:**
- **Entry Points**: Always specify where flow is triggered (phase.step format)
- **Exit Points**: Clearly indicate where flow completes or transitions
- **Cross-Flow Integration**: Link related flows and shared processes
- **Screen Integration**: Connect flows to specific user interface elements

## Success Criteria & Performance Standards

### **Process Performance Standards**
- **Total Generation Time**: 5-8 minutes for complete blueprint creation
- **TDD Analysis Speed**: <2 minutes for intelligent recommendation generation
- **User Decision Time**: <2 minutes per Smart Step validation
- **Architecture Acceptance**: >90% acceptance rate for primary recommendations

### **Generated Blueprint Quality Standards**
- **TDD Alignment**: 100% coverage of TDD functional and technical requirements
- **PRD Integration**: All PRD user stories mapped to blueprint workflows
- **Cross-Reference Accuracy**: All flow references properly linked and navigable
- **Implementation Readiness**: Blueprint provides sufficient detail for immediate development start

### **Framework Effectiveness Metrics**
- **Speed Improvement**: 3-4x faster than traditional step-by-step blueprint creation
- **User Satisfaction**: >95% satisfaction with Smart Steps process and generated blueprints
- **Implementation Success**: Projects built from generated blueprints achieve >90% successful completion
- **Technical Accuracy**: Generated architectures align with TDD decisions and constraints

### **Smart Steps Intelligence Metrics**
- **Recommendation Quality**: >85% of users choose primary recommendations over alternatives
- **TDD Integration Accuracy**: Generated architecture patterns match TDD technical decisions
- **Decision Support Quality**: Users feel confident in blueprint decisions after Smart Steps process
- **Alternative Value**: When users choose alternatives, alternatives address real needs and constraints

## Framework Activation Example

### **Complete Session Flow Template**
```
User: "Generate blueprint for [project-name]"

AI: "Architecture recommendations from your TDD:

**[SMART_RECOMMENDATION]**
- [Key pattern characteristics]
- [TDD alignment reasoning]

Alternatives: A) [Alternative 1] B) [Alternative 2]

[COMPLETE ARCHITECTURE SECTIONS 1-3]

Approve or choose alternative?"

User: "[Approval/Selection]"

AI: "Flow specifications:

**Features**: [Feature breakdown]
**Processes**: [Process breakdown] 
**Complexity**: [Complexity level]

Alternatives: A) [Simpler] B) [More complex]

Approve?"

User: "[Approval]"

AI: "Output format: A) Single document B) Modular files. Choose:"

User: "[Format choice]"

AI: "Generating complete blueprint..."

[DELIVERS COMPLETE 5-SECTION BLUEPRINT]

AI: "Complete! Your blueprint includes:
- Sections 1-3: Complete architecture
- Section 4: [X] Feature Flow Specifications  
- Section 5: [Y] Process Flow Specifications
- Embedded tracking system
- Ready for development execution"
```

*Smart Steps Blueprint Framework: TDD Intelligence + Rapid Validation + Complete Architecture*
*Performance Target: Complete Blueprint in 5-8 minutes with 90% Recommendation Acceptance*
*Quality Standard: Intelligent Speed with Architectural Excellence*