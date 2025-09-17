# Market Data Component - Everything You Need to Know

## Why does this need to exist?

The Market Data Component is the **foundational data engine** that powers the entire AI Trading Platform. Without reliable, real-time market data with accurate indicator calculations, none of the other components (Chart, AI, Tools, etc.) can function properly.

Here's the core problem this component solves:
- **Raw market data isn't enough** - other components need processed data with indicators already calculated
- **Data reliability is critical** - trading decisions depend on accurate, timely data with zero tolerance for errors
- **Multiple consumers need data** - Chart needs OHLCV, AI needs indicators, Tools need historical data, all simultaneously
- **Real-time streaming is essential** - batch updates aren't sufficient for active trading analysis

**Current State Problems:**
- MetaAPI provides raw data but doesn't handle indicator calculations or local storage
- Other components would need to calculate indicators independently (inefficient and error-prone)
- No centralized data quality monitoring or error handling
- No local caching for historical data analysis

**The Market Data Component Vision:**
A reliable data service that streams real-time forex data, calculates technical indicators on-the-fly, stores historical data locally, and provides clean interfaces for all other platform components. Think "Bloomberg Terminal data service" but focused specifically on forex with the indicators and timeframes needed for the AI trading platform.

This component must exist first because every other component depends on having access to reliable, processed market data.

## Who's going to use this thing?

### **Primary Users: Other Platform Components**

**Chart Component** (Future Week 3-4):
- **Needs**: Real-time OHLCV data for candlestick display
- **Usage**: Subscribes to price updates for specific pairs/timeframes
- **Requirements**: Sub-second latency, clean data format, timeframe switching

**Tool Component** (Future Week 5-6):
- **Needs**: Current prices + technical indicators for pattern analysis
- **Usage**: Queries current conditions, scans across multiple pairs
- **Requirements**: Batch data access, indicator values, historical lookback

**Conversation/AI Component** (Future Week 7-8):  
- **Needs**: Market context and indicator values for intelligent responses
- **Usage**: AI asks "what's current EURUSD RSI?" and gets immediate answer
- **Requirements**: Simple query interface, comprehensive indicator coverage

**Canvas Component** (Future Week 9-10):
- **Needs**: Data for widgets and dashboard displays  
- **Usage**: Risk dashboards, watchlist displays, summary statistics
- **Requirements**: Aggregated data, multiple pair monitoring

**Event Component** (Future Week 11-12):
- **Needs**: Real-time data for alert monitoring and trade tracking
- **Usage**: Monitors price levels, detects pattern confirmations
- **Requirements**: Event-driven updates, threshold monitoring

### **Secondary User: Developer (Me)**

**During Development:**
- **Needs**: Test interface to verify data quality and indicator accuracy
- **Usage**: Monitor connection status, validate calculations, debug data issues
- **Requirements**: Simple UI for data inspection, error logging, connection health

**What I Need From This Component:**
- **Reliable Data Streaming**: Never miss price updates during market hours
- **Accurate Indicator Calculations**: RSI, Moving Averages, Bollinger Bands calculated correctly
- **Clean Data Interfaces**: Other components get data in consistent, usable formats
- **Error Transparency**: Always know when data feed issues occur
- **Historical Data Access**: Support backtesting and analysis needs

## What exactly will people do with it?

### **Core Data Service Functions**

### 1. Real-Time Data Streaming
**What happens**: Continuously streams live forex price data from MetaAPI
**Component experience**:
- Chart Component subscribes: `market_data.subscribe('EURUSD', '1H', callback)`
- Receives updates: `{pair: 'EURUSD', timeframe: '1H', open: 1.0850, high: 1.0865, low: 1.0840, close: 1.0860, timestamp: '2024-03-15T10:00:00Z'}`
- Updates happen in real-time as new candles form and complete

### 2. Technical Indicator Calculations  
**What happens**: Calculates technical indicators automatically as new data arrives
**Component experience**:
- Tool Component queries: `market_data.get_indicators('GBPUSD', '4H')`
- Gets response: `{rsi_14: 65.3, sma_20: 1.2650, bb_upper: 1.2680, bb_lower: 1.2620, ...}`
- Indicators update automatically with each new price bar

### 3. Historical Data Access
**What happens**: Provides access to historical price data and indicator values
**Component experience**:
- AI Component asks: `market_data.get_history('USDJPY', '1H', lookback=100)`
- Gets 100 candles of historical data with pre-calculated indicators
- Supports backtesting and pattern analysis workflows

### 4. Multi-Pair Monitoring
**What happens**: Simultaneously tracks multiple currency pairs across different timeframes
**Component experience**:
- Canvas Component requests: `market_data.get_current_prices(['EURUSD', 'GBPUSD', 'USDJPY'])`
- Gets current prices for dashboard display
- Event Component monitors: multiple pairs for alert conditions

### 5. Data Quality Management
**What happens**: Monitors data feed health and handles connection issues
**Component experience**:
- Components receive: `data_quality_alert` events when issues detected
- System publishes: `feed_connected`, `feed_disconnected`, `data_delayed` events
- Other components can respond appropriately to data quality issues

### **Technical Interface Requirements**

**Data Subscription Interface:**
```python
# Components subscribe to real-time updates
market_data.subscribe(pair, timeframe, callback_function)
market_data.unsubscribe(pair, timeframe, callback_function)
```

**Current Data Query Interface:**
```python
# Components get current market state
current_prices = market_data.get_current_prices(pairs_list)
indicators = market_data.get_indicators(pair, timeframe)
latest_candle = market_data.get_latest_candle(pair, timeframe)
```

**Historical Data Interface:**
```python
# Components access historical data
history = market_data.get_history(pair, timeframe, start_date, end_date)
history_with_indicators = market_data.get_history_with_indicators(pair, timeframe, lookback_bars)
```

**Event Publishing:**
```python
# Market Data publishes events other components subscribe to
EventBus.publish('price_update', {pair, timeframe, candle_data})
EventBus.publish('data_quality_alert', {issue_type, affected_pairs})
EventBus.publish('feed_status_change', {status, timestamp})
```

### **Data Storage Requirements**

**Local Data Storage:**
- **SQLite database** for historical price data and indicators
- **In-memory caching** for real-time data and recent calculations
- **Configurable retention** (e.g., 2 years historical, 24 hours real-time cache)

**Data Structure:**
- **Price data**: OHLCV with timestamp, stored by pair/timeframe
- **Indicator data**: Associated with price data, calculated on-demand
- **Metadata**: Data quality metrics, last update timestamps

### **Supported Markets & Indicators**

**Currency Pairs:**
- **Major Pairs**: EURUSD, GBPUSD, USDJPY, USDCHF, AUDUSD, USDCAD, NZDUSD
- **Minor Pairs**: EURGBP, EURJPY, GBPJPY (expandable list)

**Timeframes:**
- **Primary**: 1H, 4H (main execution timeframes)
- **Secondary**: 15M, 1D (context and confirmation)
- **Future**: 5M, 1W (if needed by other components)

**Technical Indicators:**
- **Trend**: SMA (20, 50, 200), EMA (12, 26)
- **Momentum**: RSI (14), MACD (12,26,9)
- **Volatility**: Bollinger Bands (20,2), ATR (14)
- **Volume**: Volume (where available from MetaAPI)

## How will we know it's working?

### **Core Reliability Success**
- **Data Streaming Uptime**: 99.5%+ uptime during market hours (21 hours/day, 5 days/week)
- **Zero Data Loss**: No missing price updates or candles during active market periods  
- **Latency Performance**: Price updates delivered to subscribed components within 1-2 seconds of MetaAPI receipt
- **Indicator Accuracy**: All technical indicator calculations match reference implementations (TradingView, MT5)

### **Integration Success Criteria**
- **Clean Component Integration**: Other components can subscribe, query, and receive data without errors
- **Event System Reliability**: Published events reach subscribed components 100% of the time
- **Memory Management**: System handles 24/7 operation without memory leaks or degradation
- **Concurrent Access**: Multiple components can access data simultaneously without conflicts

### **Data Quality Success**
- **Connection Recovery**: Automatic reconnection to MetaAPI within 30 seconds of disconnection
- **Error Detection**: Data quality issues detected and reported within 1 minute
- **Historical Data Integrity**: No gaps in historical data storage, accurate backtesting support
- **Indicator Consistency**: Same indicator values across different component queries

### **Developer Experience Success**  
- **Simple Testing**: Can easily verify data accuracy through test UI
- **Clear Error Messages**: Data issues provide actionable error information
- **Performance Monitoring**: Can monitor data feed performance and system health
- **Easy Configuration**: Can add new pairs, timeframes, or indicators without major code changes

### **Specific Success Tests**

**Week 1 Success Check:**
- MetaAPI connection established and streaming price data
- Basic indicator calculations working correctly
- SQLite storage functioning without errors
- Test UI shows real-time data updates

**Week 2 Success Check:**  
- Multi-pair, multi-timeframe streaming stable
- Historical data queries return accurate results
- Event publishing system working
- Ready for Chart Component integration (Week 3)

**Integration Success Check:**
- Chart Component successfully displays Market Data feeds
- No data-related errors when Chart Component switches pairs/timeframes
- System performance remains stable with Chart Component connected

### **Performance Benchmarks**
- **Memory Usage**: < 500MB for typical operation (7 pairs, 4 timeframes, 90 days history)
- **CPU Usage**: < 10% during normal operation, < 25% during high-activity periods
- **Database Size**: < 1GB for 2 years of 1H data across major pairs
- **Query Response**: < 100ms for current data queries, < 500ms for historical queries

**Success Question**: "Can other components rely on Market Data Component for accurate, timely data without worrying about data quality or availability?"

When the answer is "absolutely yes," the Market Data Component has succeeded.

## What are we definitely NOT building?

### **Not a Trading Platform**
- **No order execution** - this component only handles market data, not trades
- **No account management** - not connecting to trading accounts or managing positions  
- **No trade tracking** - Event Component will handle trade-related data later
- **No portfolio monitoring** - focused purely on market price data

### **Not a Charting System**
- **No visual displays** - Chart Component handles all visualization
- **No chart annotations** - Market Data just provides raw price/indicator data
- **No user interaction** - no clicking, drawing, or chart manipulation
- **No chart layouts** - purely a data service for other components

### **Not an Analysis Engine**  
- **No pattern recognition** - Tool Component handles pattern detection
- **No trading signals** - just provides data, doesn't interpret it
- **No market analysis** - AI Component handles analysis and reasoning
- **No strategy logic** - no trading rules or decision making

### **Not a Complete Data Solution**
- **No fundamental data** - price and technical indicators only
- **No news integration** - Event Component may handle news later
- **No economic calendar** - focused on price action data
- **No market sentiment data** - just OHLCV and technical indicators

### **Technical Scope Boundaries**
- **No data visualization** - purely backend data service
- **No user interface beyond test UI** - other components handle all user interaction
- **No advanced data analytics** - basic indicator calculations only
- **No machine learning** - no predictive models or AI analysis

### **Integration Boundaries**  
- **No direct AI integration** - AI Component will query Market Data, not vice versa
- **No alert logic** - provides data to Event Component, doesn't generate alerts
- **No workflow management** - other components coordinate workflows
- **No state management** - just handles data state, not application state

### **Data Source Boundaries**
- **MetaAPI only initially** - single data source to start, not multiple feeds
- **Forex only** - no stocks, crypto, or other asset classes  
- **No exotic pairs** - major and minor pairs only
- **No tick data** - minute-level granularity maximum

### **What Success Doesn't Include**
- **Pretty interfaces** - test UI is functional only, not polished
- **Advanced error recovery** - basic reconnection only, not sophisticated resilience
- **Performance optimization** - adequate performance, not maximum efficiency
- **Comprehensive logging** - essential error logging only

**Boundary Principle**: Market Data Component is a **specialized data service** that focuses exclusively on reliable forex price data and basic technical indicators. Every feature decision should support providing clean, accurate, timely data to other platform components.

## Additional Context for Implementation

### **External Dependencies**
- **MetaAPI Integration**: Primary data source for real-time forex feeds
- **SQLite Database**: Local storage for historical data and caching
- **Technical Indicator Libraries**: Python libraries for calculation accuracy (TA-Lib, Pandas-TA)

### **Development Approach**
- **Start Simple**: Get basic EURUSD 1H data streaming first
- **Build Incrementally**: Add pairs, timeframes, and indicators gradually
- **Test Thoroughly**: Validate every indicator calculation against known references
- **Monitor Performance**: Ensure system can handle 24/7 operation

### **Key Technical Decisions**
- **Data Format**: Use standardized timestamp format (ISO 8601) and decimal precision
- **Error Handling**: "Fail loud" approach - never provide bad data silently
- **Memory Management**: Implement data retention policies to prevent unlimited growth
- **Threading**: Use appropriate threading for real-time updates without blocking queries

### **Integration Preparation**
- **Event Bus Ready**: Prepare event publishing system for future component integration
- **Clean Interfaces**: Design component interfaces that other components can easily consume
- **Documentation**: Document data formats and interfaces for future component developers (me)

### **Success Dependencies**
- **MetaAPI Reliability**: External data source must provide consistent, accurate data
- **Internet Connectivity**: Stable connection required for real-time streaming
- **System Performance**: Adequate CPU/memory for 24/7 data processing

This Market Data Component serves as the **reliable foundation** that enables all other platform components to focus on their specific functionality without worrying about data quality or availability.