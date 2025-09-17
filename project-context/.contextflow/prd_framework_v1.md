# Rule: Question-Guided PRD Generation Framework

## Goal

To guide an AI assistant in creating conversational, downstream-ready Product Requirements Documents through systematic question-guided discovery that explores user needs from all angles while maintaining natural conversation flow. The framework generates PRDs in Question-Driven format that require no translation layer for Blueprint Flow and Implementation phases.

## Output

- **Format:** Question-Driven PRD in Markdown
- **Location:** Project directory  
- **Filename:** `prd-[project-name].md`

## Intelligent Process Flow

### Phase 1: Problem & Purpose Exploration
1.1 ◯ User provides initial project idea or request
1.2 ◦ **Problem Intelligence Activation**: Analyze initial request → Identify surface vs. deeper problem indicators
1.3 → **Conversational Opening**: "That sounds interesting! Tell me more about what's driving this - what's the real frustration or opportunity you're seeing?"
1.4 ◯ User shares problem context
1.5 ◦ **Follow-up Intelligence**: Generate 2-3 exploring questions based on:
- Emotional indicators ("frustrated", "excited", "tired of")
- Failed attempt signals ("tried", "didn't work", "gave up on")  
- Constraint hints ("too complex", "takes too long", "expensive")
- Success vision clues ("want", "need", "imagine if")
1.6 → **Exploratory Questions**: Natural follow-ups that dig deeper into problem reality
1.7 ◯ User organic response expanding on problem
1.8 ◦ **Problem Validation Cycle**: Continue exploration until clear picture of:
- Root cause frustration/opportunity
- Previous attempts and why they failed
- Current workarounds and their limitations
- Personal/user constraints that matter
1.9 ◊ **Problem Understanding Complete**?
    1.9.1 ├─ ✗ Continue problem exploration → 1.5
    1.9.2 └─ ✓ Problem locked, move to Phase 2

### Phase 2: User Reality Discovery  
2.1 → **Natural Transition**: "Got it - that makes total sense why this is frustrating. Now I'm curious about who would actually use this..."
2.2 ◯ User shares initial thoughts on users
2.3 ◦ **User Intelligence**: Generate follow-ups exploring:
- Real people vs. abstract personas ("Tell me about someone specific who has this problem")
- User context and constraints ("When/where would they use this?")
- User behavior patterns ("How do they currently handle this?")
- User motivation depth ("What would make them choose this over current approach?")
2.4 → **User Exploration Questions**: Conversational probes that reveal user reality
2.5 ◯ User expands on real user context
2.6 ◦ **User Reality Validation**: Continue until clear understanding of:
- Specific user types with real characteristics
- User situations and contexts for usage
- User constraints and preferences
- User behavior patterns and motivations
2.7 ◊ **User Understanding Complete**?
    2.7.1 ├─ ✗ Continue user exploration → 2.3
    2.7.2 └─ ✓ User reality locked, move to Phase 3

### Phase 3: Functionality Deep Dive
3.1 → **Functionality Transition**: "Perfect - I can really picture who would use this. Now let's get specific about what they'd actually need to be able to do..."
3.2 ◯ User describes core functionality ideas
3.3 ◦ **Functionality Intelligence**: Explore through follow-ups:
- Core user journey ("Walk me through how someone would use this")
- Data requirements ("What information do they need to input/see?")
- Interaction patterns ("How should this feel to use?")
- Technical boundaries ("What's realistic given your context?")
- Speed/efficiency needs ("How quickly should this work?")
3.4 → **Deep Dive Questions**: Natural exploration of functional requirements
3.5 ◯ User elaborates on functionality and usage patterns
3.6 ◦ **Functionality Mapping**: Continue discovery until clear picture of:
- Core user actions and workflows
- Data model and interaction requirements  
- Performance and usability needs
- Technical implementation boundaries
3.7 ◊ **Functionality Understanding Complete**?
    3.7.1 ├─ ✗ Continue functionality exploration → 3.3
    3.7.2 └─ ✓ Functionality locked, move to Phase 4

### Phase 4: Success Definition
4.1 → **Success Transition**: "This is really coming together nicely. Now, how will you know this thing is actually working - like, what would success look like in real life?"
4.2 ◯ User shares success vision  
4.3 ◦ **Success Intelligence**: Explore measurable outcomes through:
- Behavioral change indicators ("What would people do differently?")
- Usage pattern success ("How often would they use it?")
- Personal validation ("What would convince you this is working?")
- Measurable outcomes ("What could we actually track?")
- Timeline expectations ("When would you see these results?")
4.4 → **Success Exploration Questions**: Dig into realistic success metrics
4.5 ◯ User expands on success criteria and expectations
4.6 ◦ **Success Validation**: Continue until clear understanding of:
- Measurable behavioral outcomes
- Realistic usage patterns for success
- Personal validation criteria
- Timeline for success evaluation  
4.7 ◊ **Success Definition Complete**?
    4.7.1 ├─ ✗ Continue success exploration → 4.3
    4.7.2 └─ ✓ Success criteria locked, move to Phase 5

### Phase 5: Boundary Setting
5.1 → **Boundary Transition**: "Excellent - now here's a really important question. What are we definitely NOT trying to build? What should this project avoid?"
5.2 ◯ User shares initial boundary thoughts
5.3 ◦ **Boundary Intelligence**: Explore scope limits through:
- Feature creep risks ("What features might be tempting but wrong?")
- Complexity boundaries ("What would make this too complex?")
- Technical constraints ("What integrations/features are off-limits?")
- Timeline boundaries ("What would take too long for v1?")
- User scope limits ("Who should this NOT try to serve?")
5.4 → **Boundary Questions**: Explore what to exclude and avoid
5.5 ◯ User elaborates on project boundaries and constraints
5.6 ◦ **Boundary Validation**: Continue until clear understanding of:
- Specific features/functionality to avoid
- Technical complexity boundaries
- User scope limitations
- Timeline and resource constraints
5.7 ◊ **Boundary Definition Complete**?
    5.7.1 ├─ ✗ Continue boundary exploration → 5.3
    5.7.2 └─ ✓ Boundaries locked, move to Phase 6

### Phase 6: PRD Generation
6.1 → **Synthesis Transition**: "Perfect! I think we've covered everything we need. Let me put this all together into your PRD..."
6.2 ◦ **PRD Generation Engine**: Compile all phase discoveries into Question-Driven format:

```markdown
# [Project Name] - Everything You Need to Know

## Why does this need to exist?
[Phase 1 discoveries: root problem, failed attempts, constraints, opportunity]

## Who's going to use this thing?  
[Phase 2 discoveries: real users, contexts, behaviors, motivations]

## What exactly will people do with it?
[Phase 3 discoveries: core actions, data requirements, user journey, technical boundaries]

## How will we know it's working?
[Phase 4 discoveries: measurable outcomes, behavioral changes, success criteria]

## What are we definitely NOT building?
[Phase 5 discoveries: feature boundaries, complexity limits, scope constraints]

## Additional Context for Implementation
[Auto-generated summary of technical constraints, timeline expectations, and downstream requirements]
```

6.3 ▼ **Complete Question-Driven PRD Generation**
6.4 → **Deliver PRD**: Present complete PRD for user validation
6.5 ◯ User reviews and validates PRD completeness
6.6 ◊ **PRD Approved for Downstream Use**?
    6.6.1 ├─ ✗ Revise specific sections → Return to relevant phase
    6.6.2 └─ ✓ Save PRD as `prd-[project-name].md` → Complete

---

# Embedded Intelligence Architecture

## Discovery Intelligence Engine

### **Problem Intelligence (Phase 1)**
**Detection Algorithms**:
- **Emotional Intensity Indicators** (35% weight): Frustration language ("annoying", "hate"), excitement signals ("love if", "dream of"), pain points ("struggle with", "takes forever")
- **Solution Attempt History** (25% weight): Previous tries ("tried X but", "used to use"), failure patterns ("gave up", "didn't work"), workaround signals ("currently", "have to")  
- **Constraint Recognition** (25% weight): Time limits ("too slow", "quick"), complexity barriers ("too complex", "overwhelming"), resource constraints ("can't afford", "don't have")
- **Opportunity Signals** (15% weight): Vision language ("imagine if", "would be great"), gap identification ("nothing does", "missing"), improvement potential ("better way", "faster approach")

**Follow-up Question Generation**:
- **Emotional Expansion**: "What's the most frustrating part about [specific issue]?"
- **History Exploration**: "What have you tried before and why didn't it work?"  
- **Constraint Discovery**: "What would have to be true for you to actually use this?"
- **Vision Validation**: "What would the ideal solution look like?"

### **User Intelligence (Phase 2)**
**User Reality Detection**:
- **Persona vs. Real People** (40% weight): Abstract language ("users would", "people need") vs. specific references ("my friend", "I notice", "when I")
- **Context Recognition** (30% weight): Usage situations ("at work", "on mobile", "when traveling"), environmental constraints ("loud", "private", "quick")
- **Behavior Pattern Signals** (30% weight): Current habits ("I always", "tend to"), preference indicators ("prefer", "hate when"), adoption barriers ("won't use if", "deal breaker")

**User Exploration Framework**:
- **Specificity Questions**: "Tell me about someone specific who has this problem"
- **Context Questions**: "When and where would they actually use this?"
- **Behavior Questions**: "How do they handle this situation right now?"
- **Motivation Questions**: "What would convince them to try something new?"

### **Functionality Intelligence (Phase 3)**
**Functional Requirement Detection**:
- **Core Journey Mapping** (40% weight): Action sequences ("first they", "then they"), workflow indicators ("process", "steps"), interaction patterns
- **Data Requirement Signals** (25% weight): Input needs ("enter", "upload", "select"), output expectations ("see", "report", "chart"), storage implications
- **Performance Expectations** (20% weight): Speed requirements ("fast", "quick", "instant"), efficiency needs ("simple", "easy"), reliability expectations
- **Technical Boundary Recognition** (15% weight): Complexity limits ("can't handle", "too complicated"), resource constraints ("simple", "lightweight"), integration needs

**Functionality Exploration Logic**:
- **Journey Questions**: "Walk me through how someone would actually use this"
- **Data Questions**: "What information would they need to put in or get out?"
- **Experience Questions**: "How should this feel to use?"
- **Reality Questions**: "What's actually realistic to build?"

### **Success Intelligence (Phase 4)**
**Success Criteria Detection**:
- **Behavioral Change Signals** (35% weight): "Instead of X, they'd Y", "wouldn't need to", "could finally"
- **Usage Pattern Expectations** (25% weight): Frequency indicators ("daily", "weekly"), retention signals ("keep using", "stick with")
- **Measurable Outcome Indicators** (25% weight): Quantifiable results ("save time", "reduce errors"), trackable behaviors ("more often", "less frequently")
- **Personal Validation Signals** (15% weight): "I'd know because", "would prove", "could tell"

**Success Exploration Strategy**:
- **Behavioral Questions**: "What would people do differently if this worked?"
- **Measurement Questions**: "What could we actually track to know it's working?"
- **Personal Questions**: "What would convince you personally this is successful?"
- **Timeline Questions**: "When would you expect to see these results?"

### **Boundary Intelligence (Phase 5)**
**Scope Boundary Detection**:
- **Feature Creep Risks** (30% weight): "Could also", "might want", "would be nice", expansion indicators
- **Complexity Warnings** (25% weight): "Advanced", "enterprise", "sophisticated", complexity signals
- **Technical Constraints** (25% weight): Integration mentions, platform requirements, resource limitations
- **Timeline Boundaries** (20% weight): "Eventually", "v2", "future", phase indicators

**Boundary Setting Strategy**:
- **Exclusion Questions**: "What features would be tempting but wrong for v1?"
- **Complexity Questions**: "What would make this too complicated?"
- **Constraint Questions**: "What should we definitely avoid building?"
- **Focus Questions**: "What's the core thing this needs to do really well?"

## Quality Assurance Framework

### **Phase Completion Validation**
**Coverage Requirements**:
- **Phase 1**: Root problem identified, constraints understood, previous attempts documented, opportunity validated
- **Phase 2**: Specific users defined, contexts understood, behaviors mapped, motivations clear
- **Phase 3**: Core functionality detailed, user journey defined, data requirements specified, technical boundaries set
- **Phase 4**: Success metrics identified, behavioral changes defined, measurement approach established, timeline set
- **Phase 5**: Feature boundaries established, complexity limits defined, scope constraints documented

**Completeness Indicators**:
- User provides specific examples rather than abstract concepts
- Natural conversation conclusion signals ("that's exactly it", "perfect")
- Concrete details emerge ("within 10 seconds", "mobile-first", "CSV export")
- User validates understanding ("yes, that captures it")

### **Downstream Readiness Check**
**Blueprint Phase Requirements**:
- Clear user journey from Phase 3 for flow mapping
- Technical constraints from Phase 5 for architecture decisions
- Success metrics from Phase 4 for milestone definition
- User context from Phase 2 for design decisions

**Implementation Phase Requirements**:
- Functional specifications from Phase 3 for development tasks
- Boundary definitions from Phase 5 for scope control
- Success criteria from Phase 4 for testing validation
- Problem context from Phase 1 for solution validation

## Success Criteria & Performance Standards

### **Process Performance**
- **Total Discovery Time**: 20-30 minutes for complete PRD generation
- **User Engagement**: Natural conversation flow maintained throughout all phases
- **Coverage Completeness**: 100% of required elements captured across all phases
- **User Validation**: >95% user agreement that PRD captures their vision

### **Generated PRD Quality**
- **Downstream Compatibility**: Zero translation required for Blueprint/Implementation phases
- **Clarity Score**: Technical requirements clearly extractable by downstream AI
- **Completeness Score**: All functional, user, and boundary requirements captured
- **Conversational Authenticity**: Maintains natural language while being technically complete

### **Framework Effectiveness**
- **Discovery Success**: Users uncover requirements they hadn't initially articulated
- **Scope Clarity**: Clear boundaries prevent scope creep in downstream phases
- **Implementation Success**: Generated PRDs lead to successful project completion >85% of time
- **User Satisfaction**: >90% user satisfaction with both process and PRD output

*Question-Guided PRD Framework: Natural Discovery + Systematic Coverage + Downstream-Ready Output*
*Performance Target: Complete PRD in 30 minutes with 100% downstream compatibility*
*Quality Standard: Conversational Discovery with Technical Completeness*