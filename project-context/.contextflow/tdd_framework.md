# Rule: Hybrid TDD Generation Framework

## Goal

To guide an AI assistant in creating comprehensive Technical Design Documentation (TDD) through rapid preference gathering followed by intelligent batch configuration recommendations. The framework analyzes existing PRDs and user preferences to generate complete technical designs that require minimal back-and-forth while maintaining technical depth and accuracy.

## Output

- **Format:** Technical Design Documentation in Markdown
- **Location:** `02-design/`
- **Filename:** `design-[project-name].md`

## Intelligent Process Flow

### Phase 1: PRD Analysis & Context Setup
1.1 ◯ User requests TDD generation with PRD reference
1.2 ◦ **PRD Intelligence Activation**: Analyze PRD for:
- Functional complexity level (simple/moderate/complex)
- Performance requirements (speed, scale, reliability needs)
- User interaction patterns (single-user, small team, enterprise)
- Technology constraints mentioned in PRD
- Integration requirements and external dependencies
1.3 → **Context Confirmation**: "I've analyzed your [project] PRD. Ready for quick preference gathering to generate your technical design?"
1.4 ◯ User confirms readiness for preference gathering
1.5 ◊ **PRD Analysis Complete**?
    1.5.1 ├─ ✗ Request PRD clarification → 1.2
    1.5.2 └─ ✓ Move to Phase 2

### Phase 2: Rapid Preference Gathering
2.1 → **Preference Collection Setup**: "Quick context gathering - 4 key preference areas to configure your technical design:"
2.2 ◦ **Preference Intelligence**: Generate 4 core preference sets based on PRD analysis:

**Set 1: Technical Complexity Preference**
- A) **Maximum Simplicity**: Minimal dependencies, straightforward architecture
- B) **Balanced Approach**: Some complexity for better features/performance  
- C) **Future-Proof**: More sophisticated architecture for scalability

**Set 2: Performance vs Speed Trade-off**
- A) **Fast Development**: Quick to build, optimize later if needed
- B) **Balanced Performance**: Good performance without over-engineering
- C) **Performance-First**: Optimize for speed/scale from the start

**Set 3: Infrastructure Preference**
- A) **Minimal Infrastructure**: Static hosting, client-side, simple deployment
- B) **Moderate Infrastructure**: Cloud services, some backend complexity
- C) **Full Infrastructure**: Comprehensive backend, advanced deployment pipeline

**Set 4: Team/Collaboration Context**
- A) **Solo Developer**: Simple setup, minimal collaboration tools
- B) **Small Team**: Some collaboration features, shared development
- C) **Team/Enterprise**: Full collaboration, multiple environments, proper DevOps

2.3 → **Batch Preference Presentation**: Present all 4 preference sets simultaneously with clear A/B/C options
2.4 ◯ User selects preferences (e.g., "B, A, B, A")
2.5 ◦ **Preference Validation**: Confirm choices make sense together
2.6 ◊ **Preferences Confirmed**?
    2.6.1 ├─ ✗ "Which preference would you like to adjust?" → 2.3
    2.6.2 └─ ✓ Preferences locked, move to Phase 3

### Phase 3: Intelligent Configuration Generation
3.1 → **Configuration Processing**: "Perfect! Generating your configured technical design based on PRD analysis + your preferences..."
3.2 ◦ **Configuration Intelligence Engine**: Generate comprehensive recommendations using:
- PRD functional requirements + user preferences
- Technical pattern matching based on complexity level
- Technology stack optimization for chosen infrastructure
- Architecture pattern selection based on team context
- Security and performance configurations matching preferences

3.3 ◦ **Smart Recommendation Generation**:

**System Architecture Recommendation**
- Architecture pattern with rationale based on PRD + preferences
- Technology stack with justification
- Component relationships and data flow
- Modification options (A/B/C alternatives)

**Database Design Recommendation**  
- Schema design based on PRD data requirements
- Storage choice optimized for infrastructure preference
- Performance considerations matching user choices
- Modification options for different approaches

**API Design Recommendation**
- API pattern matching complexity and team preferences
- Authentication approach based on user context
- Endpoint structure derived from PRD functionality
- Modification options for different patterns

**UI Architecture Recommendation**
- Frontend architecture matching team and complexity choices
- Component structure based on PRD user flows
- State management approach for chosen tech stack
- Modification options for different frameworks

**Deployment Strategy Recommendation**
- Infrastructure setup matching infrastructure preference
- CI/CD approach based on team context
- Environment strategy based on complexity choice
- Modification options for different deployment patterns

3.4 → **Batch Configuration Presentation**: Present all recommendations simultaneously with rationales and modification options
3.5 ◯ User reviews and validates/modifies recommendations
3.6 ◊ **Configuration Approved**?
    3.6.1 ├─ ✗ "What would you like to adjust?" → Return to specific recommendation area
    3.6.2 └─ ✓ Configuration locked, move to Phase 4

### Phase 4: TDD Generation
4.1 → **TDD Generation Setup**: "Excellent! Generating your complete Technical Design Documentation..."
4.2 ◦ **TDD Generation Engine**: Create comprehensive TDD including:

```markdown
# [Project Name] - Technical Design Documentation

## Design Overview
[Configuration summary with key architectural decisions and rationale]

## System Architecture
[Detailed architecture with component relationships, technology stack, and data flow]

## Database Design
[Complete schema, data models, relationships, and storage considerations]

## API Design
[Endpoint specifications, authentication, data structures, and error handling]

## User Interface Architecture
[Frontend structure, component hierarchy, state management, and responsive design]

## App Logic Flows
[Detailed step-by-step flows for all core functionality from PRD]

## Security Design
[Authentication, authorization, data protection, and security measures]

## Performance Considerations
[Optimization strategies, caching, scalability, and monitoring]

## Integration Points
[Third-party services, external APIs, and system dependencies]

## Deployment Architecture
[Infrastructure, hosting, CI/CD pipeline, and environment management]

## Development Workflow
[Team processes, code organization, testing strategy, and quality gates]

## Technical Implementation Plan
[Phase breakdown, dependency management, and milestone definitions]
```

4.3 ▼ **Complete TDD Generation**
4.4 → **Deliver TDD**: Present complete technical design documentation
4.5 ◯ User reviews TDD completeness and accuracy
4.6 ◊ **TDD Approved for Implementation**?
    4.6.1 ├─ ✗ "Which section needs adjustment?" → Return to relevant area
    4.6.2 └─ ✓ Save TDD as `design-[project-name].md` → Complete

---

# Embedded Intelligence Architecture

## PRD Analysis Intelligence

### **Complexity Assessment Algorithm**
**Functional Complexity Detection**:
- **Simple** (30% weight): Basic CRUD, single user, minimal integrations, straightforward workflows
- **Moderate** (40% weight): Multi-user, some integrations, moderate data relationships, business logic
- **Complex** (30% weight): Advanced workflows, multiple integrations, complex data models, enterprise features

**Performance Requirement Detection**:
- **Speed Indicators**: "fast", "quick", "instant", "under X seconds", real-time requirements
- **Scale Indicators**: "multiple users", "concurrent", "high volume", growth expectations
- **Reliability Indicators**: "always available", "can't go down", "mission critical", uptime requirements

**Team Context Recognition**:
- **Solo Indicators**: "I", "my project", "personal", single user references
- **Small Team Indicators**: "we", "team", 2-10 user references, collaboration mentions
- **Enterprise Indicators**: "organization", "company", role-based access, compliance requirements

## Preference Intelligence Engine

### **Configuration Mapping Logic**
**Simplicity Preference → Architecture Choices**:
- **Maximum Simplicity**: Static sites, client-side storage, minimal backend
- **Balanced**: Simple backend, cloud services, moderate complexity
- **Future-Proof**: Microservices, advanced infrastructure, scalable patterns

**Performance Preference → Technology Selection**:
- **Fast Development**: Rapid prototyping stacks, simple deployment
- **Balanced**: Proven technologies, good performance characteristics  
- **Performance-First**: Optimized stacks, advanced caching, monitoring

**Infrastructure Preference → Deployment Strategy**:
- **Minimal**: Static hosting, CDN, simple CI/CD
- **Moderate**: Cloud platforms, managed services, basic DevOps
- **Full**: Container orchestration, advanced monitoring, multi-environment

**Team Preference → Collaboration Tools**:
- **Solo**: Simple processes, minimal overhead, individual workflows
- **Small Team**: Shared repositories, basic project management
- **Enterprise**: Advanced collaboration, security, compliance processes

## Smart Recommendation Engine

### **Technology Stack Optimization**
**Pattern Matching Algorithm**:
- Match PRD requirements with proven technology patterns
- Consider user preferences for complexity and team context
- Optimize for infrastructure and performance choices
- Provide rationale for each technology selection

**Alternative Generation**:
- Generate 2-3 alternative approaches for each major decision
- Provide clear trade-offs and implications
- Consider migration paths and future scalability
- Maintain consistency across architectural choices

### **Schema Generation Intelligence**
**Data Model Extraction**:
- Extract entities and relationships from PRD functional requirements
- Generate appropriate field types and constraints
- Consider performance implications of schema design
- Include audit trails and metadata based on complexity preferences

**Storage Optimization**:
- Match storage choice to infrastructure preferences
- Consider data access patterns from PRD user flows
- Optimize for team collaboration and deployment choices
- Plan for scaling based on performance preferences

## Quality Assurance Framework

### **Configuration Coherence Validation**
**Consistency Checking**:
- Technology stack components work together effectively
- Architecture supports all PRD functional requirements
- Preferences don't create conflicting technical choices
- Security and performance considerations properly integrated

**Completeness Verification**:
- All PRD functionality addressed in technical design
- Infrastructure supports expected load and usage patterns
- Team workflow matches collaboration preferences
- Deployment strategy supports chosen technology stack

### **Technical Feasibility Assurance**
**Implementation Validation**:
- Chosen technologies can deliver PRD requirements
- Architecture complexity matches team capabilities
- Performance targets achievable with selected approach
- Security requirements properly addressed

**Resource Alignment**:
- Infrastructure costs match project expectations
- Development complexity aligns with team context
- Timeline realistic for chosen architectural approach
- Maintenance requirements sustainable for team size

## Success Criteria & Performance Standards

### **Process Performance**
- **Total TDD Generation Time**: 10-15 minutes for complete technical design
- **Preference Gathering Efficiency**: 4 preference sets, <3 minutes total selection time
- **Configuration Accuracy**: >90% of recommendations accepted without modification
- **User Satisfaction**: >95% satisfaction with both speed and technical depth

### **Generated TDD Quality**
- **Implementation Readiness**: TDD provides sufficient detail for immediate development start
- **Technical Accuracy**: All recommended technologies and patterns work together effectively
- **PRD Alignment**: 100% of PRD functional requirements addressed in technical design
- **Architecture Coherence**: System architecture supports all specified functionality and constraints

### **Framework Effectiveness**
- **Speed Improvement**: 3-5x faster than traditional one-question-at-a-time design process
- **Technical Depth**: Generated TDD comparable in quality to traditional detailed design process
- **Implementation Success**: Projects built from generated TDD achieve >85% successful completion rate
- **User Adoption**: Framework generates TDD that teams actually use and follow during implementation

*Hybrid TDD Framework: Rapid Preference Gathering + Intelligent Configuration + Complete Technical Design*
*Performance Target: Complete TDD in 15 minutes with 90% recommendation acceptance*
*Quality Standard: Fast Configuration with Technical Excellence*