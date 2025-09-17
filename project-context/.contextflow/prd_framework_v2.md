# Rule: Hybrid PRD Generation Framework

## Goal

To guide an AI assistant in creating conversational, downstream-ready Product Requirements Documents through rapid preference gathering followed by intelligent batch content generation. The framework maintains the exact Question-Driven PRD structure while dramatically reducing generation time through smart recommendations and batch validation.

## Output

- **Format:** Question-Driven PRD in Markdown (exact same structure as original framework)
- **Location:** Project directory  
- **Filename:** `prd-[project-name].md`

## Intelligent Process Flow

### Phase 1: Project Concept Capture
1.1 ◯ User provides initial project idea or request
1.2 ◦ **Concept Intelligence Activation**: Analyze initial request for:
- Core problem/opportunity indicators
- User context clues (personal/business/team)
- Technical complexity signals
- Scope ambition hints
1.3 → **Concept Clarification**: "Tell me a bit more about [specific aspect that needs clarification] - just 2-3 sentences to get the full picture"
1.4 ◯ User provides additional context
1.5 ◦ **Concept Validation**: Ensure sufficient understanding for preference generation
1.6 ◊ **Concept Understanding Complete**?
    1.6.1 ├─ ✗ One more clarifying question → 1.3
    1.6.2 └─ ✓ Move to Phase 2

### Phase 2: Rapid Preference Gathering
2.1 → **Preference Setup**: "Got it! Quick preference gathering to generate your PRD efficiently - 5 key areas to configure:"
2.2 ◦ **Preference Intelligence Engine**: Generate preference sets based on concept analysis:

**Set 1: Problem Validation Level**
- A) **I Know The Problem**: Clear pain point, proven need, skip deep exploration
- B) **Need Some Validation**: Good sense of problem but want validation and depth
- C) **Full Problem Discovery**: Uncertain about root cause, need comprehensive exploration

**Set 2: User Understanding Level**  
- A) **I Am The User**: Building for myself/people exactly like me
- B) **Know My Users**: Clear understanding of target users and their needs
- C) **Need User Research**: Uncertain about user behaviors and motivations

**Set 3: Project Scope Ambition**
- A) **Simple MVP**: Minimal viable solution, core functionality only
- B) **Balanced Product**: Solid feature set, reasonable scope for success
- C) **Comprehensive Solution**: Full-featured vision, long-term product

**Set 4: Success Clarity Level**
- A) **Clear Success Vision**: Know exactly what success looks like and how to measure
- B) **Need Success Framework**: General direction but need structured success criteria
- C) **Success Exploration**: Uncertain about success definition, need discovery

**Set 5: Implementation Context**
- A) **Solo Builder**: Just me building, simple requirements and tech choices
- B) **Small Team**: 2-5 people, moderate collaboration and complexity
- C) **Professional/Enterprise**: Team project, full documentation and requirements

2.3 → **Batch Preference Presentation**: Present all 5 preference sets simultaneously
2.4 ◯ User selects preferences (e.g., "A, B, A, B, A")
2.5 ◦ **Preference Coherence Check**: Validate choices work together logically
2.6 ◊ **Preferences Confirmed**?
    2.6.1 ├─ ✗ "Which preference would you like to adjust?" → 2.3
    2.6.2 └─ ✓ Preferences locked, move to Phase 3

### Phase 3: Smart PRD Content Generation
3.1 → **Content Generation Setup**: "Perfect! Generating your complete PRD recommendations based on your project concept + preferences..."
3.2 ◦ **PRD Generation Intelligence**: Create comprehensive content recommendations using:
- Project concept analysis + user preference selections
- Question-Driven structure population with intelligent defaults
- Conversational tone matching original framework style
- Downstream-ready technical detail inclusion

3.3 ◦ **Smart Content Generation**:

**"Why does this need to exist?" Section**
- Problem analysis based on concept + problem validation level preference
- Frustration points, failed attempts, opportunity validation
- Current constraint identification and impact assessment
- Modification options for different problem angles

**"Who's going to use this thing?" Section**
- User definition based on concept + user understanding preference  
- Real user characteristics, contexts, and behaviors
- User motivation and constraint analysis
- Modification options for different user segments

**"What exactly will people do with it?" Section**
- Functionality specification based on concept + scope preference
- Core user journey and interaction patterns
- Data requirements and performance expectations
- Modification options for different scope approaches

**"How will we know it's working?" Section**
- Success criteria based on concept + success clarity preference
- Measurable outcomes and behavioral changes
- Timeline and validation approaches
- Modification options for different success frameworks

**"What are we definitely NOT building?" Section**
- Boundary definition based on all preferences
- Feature exclusions and complexity limits
- Scope constraints and timeline boundaries
- Modification options for different boundary approaches

**"Additional Context for Implementation" Section**
- Technical constraints and preferences from implementation context
- Team workflow and collaboration requirements
- Resource and timeline expectations
- Downstream handoff information

3.4 → **Batch Content Presentation**: Present complete PRD with all sections populated + rationales + modification options
3.5 ◯ User reviews and validates/modifies section recommendations
3.6 ◊ **PRD Content Approved**?
    3.6.1 ├─ ✗ "Which section needs adjustment?" → Return to specific section
    3.6.2 └─ ✓ Content locked, move to Phase 4

### Phase 4: PRD Finalization
4.1 → **PRD Generation**: "Excellent! Generating your complete Question-Driven PRD..."
4.2 ◦ **Final PRD Assembly**: Create complete PRD using exact Question-Driven structure:

```markdown
# [Project Name] - Everything You Need to Know

## Why does this need to exist?
[Generated content with conversational tone, technical depth, downstream compatibility]

## Who's going to use this thing?  
[Generated content matching user understanding preference with real user characteristics]

## What exactly will people do with it?
[Generated content matching scope preference with detailed functionality and user journey]

## How will we know it's working?
[Generated content matching success clarity preference with measurable outcomes]

## What are we definitely NOT building?
[Generated content with clear boundaries and scope constraints]

## Additional Context for Implementation
[Generated technical context, constraints, and downstream requirements]
```

4.3 ▼ **Complete Question-Driven PRD Generation** 
4.4 → **Deliver PRD**: Present complete PRD in exact agreed-upon structure
4.5 ◯ User reviews final PRD completeness and accuracy
4.6 ◊ **PRD Approved for Downstream Use**?
    4.6.1 ├─ ✗ "What needs adjustment?" → Return to relevant section
    4.6.2 └─ ✓ Save PRD as `prd-[project-name].md` → Complete

---

# Embedded Intelligence Architecture

## Concept Analysis Intelligence

### **Project Classification Algorithm**
**Problem Type Detection**:
- **Personal Tool** (30% weight): "I", "my", personal productivity, individual use cases
- **Business Solution** (35% weight): Team references, process improvement, efficiency gains
- **User-Facing Product** (35% weight): Customer mentions, user experience focus, market opportunity

**Complexity Recognition**:
- **Simple** (40% weight): Basic functionality, single user, minimal integrations
- **Moderate** (40% weight): Multi-user, some complexity, business logic
- **Complex** (20% weight): Advanced workflows, integrations, enterprise features

**Context Indicators**:
- **Solo Context**: Individual builder, personal project, simple requirements
- **Team Context**: Collaboration needs, shared access, moderate complexity
- **Professional Context**: Business requirements, compliance, full documentation

## Preference-to-Content Intelligence

### **Content Generation Mapping**
**Problem Validation Level → "Why does this need to exist?"**:
- **Level A (Known Problem)**: Focus on problem impact and opportunity validation
- **Level B (Need Validation)**: Include problem exploration with validation framework  
- **Level C (Full Discovery)**: Comprehensive problem analysis with multiple angles

**User Understanding Level → "Who's going to use this thing?"**:
- **Level A (I Am User)**: Personal context with similar user identification
- **Level B (Know Users)**: Detailed user characteristics and behavior patterns
- **Level C (Need Research)**: User research framework with discovery questions

**Scope Ambition → "What exactly will people do with it?"**:
- **Level A (Simple MVP)**: Core functionality only, minimal features
- **Level B (Balanced)**: Solid feature set with clear priorities  
- **Level C (Comprehensive)**: Full feature vision with phased approach

**Success Clarity → "How will we know it's working?"**:
- **Level A (Clear Vision)**: Specific metrics and validation approaches
- **Level B (Need Framework)**: Structured success criteria with measurement plan
- **Level C (Exploration)**: Success discovery framework with multiple indicators

**Implementation Context → All Sections**:
- **Solo Builder**: Simple language, minimal process, personal focus
- **Small Team**: Collaboration considerations, shared understanding
- **Professional**: Full documentation, stakeholder alignment, formal requirements

### **Conversational Tone Preservation**
**Style Guidelines**:
- Maintain authentic conversational language from original framework
- Include personal context and real-world examples
- Use "here's what I'm thinking" rather than corporate language
- Preserve downstream-ready technical detail integration
- Keep Question-Driven section structure exactly as agreed

## Smart Recommendation Engine

### **Content Intelligence Algorithm**
**Section Population Logic**:
- Extract relevant details from project concept for each section
- Apply preference-based depth and focus adjustments
- Maintain conversational authenticity while ensuring technical completeness
- Generate modification options for different approaches

**Coherence Validation**:
- Ensure all sections work together logically
- Validate preferences don't create conflicting requirements
- Check downstream compatibility and technical feasibility
- Maintain scope consistency across all sections

### **Modification Option Generation**
**Alternative Approach Creation**:
- Generate 2-3 alternative angles for each section
- Provide clear rationales for different approaches
- Consider user preference implications
- Maintain structural consistency across alternatives

## Quality Assurance Framework

### **PRD Completeness Validation**
**Structure Compliance**:
- Exact Question-Driven format maintained
- All required sections populated with appropriate depth
- Conversational tone preserved throughout
- Technical detail sufficient for downstream phases

**Content Quality Assurance**:
- Problem clearly defined with real-world context
- Users specified with concrete characteristics
- Functionality detailed with clear boundaries
- Success criteria measurable and realistic
- Boundaries explicit and scope-appropriate

### **Downstream Compatibility Check**
**TDD Readiness Validation**:
- Technical constraints clearly specified
- Functional requirements detailed enough for architecture decisions
- User context sufficient for design choices
- Success criteria support milestone definition
- Boundaries enable scope control during implementation

**Blueprint Flow Compatibility**:
- User journey extractable from functionality section
- Decision points clear for flow mapping
- Process requirements specified for workflow design
- Integration needs identified for system design

## Success Criteria & Performance Standards

### **Process Performance**
- **Total PRD Generation Time**: 8-12 minutes for complete PRD creation
- **Preference Gathering Efficiency**: 5 preference sets, <3 minutes selection time
- **Content Generation Accuracy**: >85% of generated content accepted without major modification
- **User Satisfaction**: >95% satisfaction with both speed and PRD quality

### **Generated PRD Quality**
- **Downstream Compatibility**: 100% compatibility with existing TDD framework (no translation needed)
- **Structure Consistency**: Exact Question-Driven format maintenance
- **Content Depth**: Equivalent depth to original conversational framework
- **Technical Completeness**: All requirements for Blueprint/Implementation phases included

### **Framework Effectiveness** 
- **Speed Improvement**: 3-4x faster than original conversational framework (8-12 min vs 25-35 min)
- **Quality Maintenance**: Generated PRDs equivalent in quality to original framework output
- **User Adoption**: >90% user preference for hybrid approach over original conversational method
- **Implementation Success**: Projects built from hybrid-generated PRDs achieve same >85% success rate

*Hybrid PRD Framework: Rapid Preference Gathering + Smart Content Generation + Question-Driven Structure*
*Performance Target: Complete PRD in 12 minutes with 85% content acceptance*
*Quality Standard: Fast Generation with Conversational Authenticity and Technical Completeness*