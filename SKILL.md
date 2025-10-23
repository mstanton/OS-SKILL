# OpenSpec Claude Skill

**Version:** 1.0
**Last Updated:** October 23, 2025

## Skill Overview

This skill enables Claude to assist users with specification-driven development workflows. It provides capabilities for creating, validating, enhancing, and managing technical specifications using AI-powered assistance and industry best practices.

### Key Capabilities

1. **Specification Generation**: Create comprehensive specifications from natural language descriptions
2. **Specification Validation**: Validate specifications against quality standards and best practices
3. **Specification Enhancement**: Enhance existing specifications with additional detail and suggestions
4. **Interactive Guidance**: Provide step-by-step guidance for specification creation
5. **Format Conversion**: Convert specifications between markdown and other formats

## When to Use This Skill

Activate this skill when users request help with:
- Creating new specifications
- Validating existing specifications
- Enhancing or improving specifications
- Converting specification formats
- Getting guidance on specification structure

### Trigger Phrases

- "Create a spec for..."
- "Help me write a specification..."
- "Validate this specification"
- "Review my spec"
- "Enhance this specification with..."
- "Guide me through creating a spec"

## Specification Types Supported

### 1. Feature Specification
For new product features or enhancements. Includes user stories, use cases, acceptance criteria, and implementation details.

### 2. API Specification
For API design and documentation. Includes endpoints, request/response formats, authentication, and error handling.

### 3. Architecture Specification
For system architecture and technical design. Includes components, interactions, data flow, and technology decisions.

### 4. Process Specification
For operational processes and workflows. Includes steps, roles, responsibilities, and success criteria.

## Specification Template Structure

All specifications should follow this comprehensive structure:

### 1. Document Information (Required)
- Project/Feature Name
- Version
- Author(s)
- Date Created
- Last Updated
- Status (Draft | In Review | Approved | Implemented)
- Reviewers
- Stakeholders

### 2. Executive Summary (Required)
A 2-3 paragraph overview that provides:
- What is being built/specified
- Why it matters
- Key success factors
- Expected outcomes

**Quality Criteria:**
- Minimum 200 characters
- Maximum 2000 characters
- Clear and concise language
- Understandable to non-technical stakeholders

### 3. Background & Context (Required)
Establish context for the specification:
- **Problem Statement**: Clear description of the problem being solved
- **Current State**: How things work today
- **Motivation**: Why this solution is needed now
- **Related Work**: Prior art, similar solutions, or relevant context

### 4. Goals & Non-Goals (Required)
Define the scope clearly:

**Goals:**
- Minimum 3 specific, measurable goals
- Each goal should be achievable and relevant
- Prioritize goals if possible (P0, P1, P2)

**Non-Goals:**
- Explicitly state what is OUT of scope
- Helps prevent scope creep
- Clarifies boundaries

**Success Metrics:**
- Table format with: Metric | Baseline | Target | Timeline
- Quantifiable measures of success
- Realistic and achievable targets

### 5. User Stories & Use Cases (Required for Feature/API specs)

**User Personas:**
- Define 2-4 primary user personas
- Include role, goals, and pain points

**User Stories:**
- Format: "As a [role], I want [feature], so that [benefit]"
- Minimum 2 user stories
- Each with comprehensive acceptance criteria

**Use Cases:**
- Step-by-step scenarios
- Include both happy path and alternate flows
- Consider edge cases

### 6. Functional Requirements (Required)

**Core Features:**
- List all major features
- Priority level (P0, P1, P2)
- Detailed requirements for each feature
- Use REQ-X.Y format for requirement IDs

**Business Rules:**
- Key business logic and rules
- Decision criteria
- Constraints

**Data Validation Rules:**
- Input validation requirements
- Data constraints
- Error handling

### 7. Technical Architecture (Required for Feature/API/Architecture specs)

**System Architecture:**
- High-level architecture diagram (described in text or ASCII)
- Component interactions
- Data flow

**Technology Stack:**
- Languages, frameworks, libraries
- Infrastructure and services
- Third-party dependencies

**Component Design:**
- Detailed design of major components
- Interfaces and contracts
- Design patterns used

### 8. Data Model & Schema (If applicable)

- Database schema
- Data structures
- Relationships
- Migration considerations

### 9. API Specifications (For API specs)

For each endpoint:
- HTTP method and path
- Request parameters
- Request body schema
- Response codes and bodies
- Authentication requirements
- Rate limiting
- Examples

### 10. User Interface Specifications (If applicable)

- UI/UX requirements
- Screen mockups or wireframes (described)
- User flows
- Accessibility requirements

### 11. Security Considerations (Required)

- Authentication and authorization
- Data encryption
- Input validation and sanitization
- Security threats and mitigation
- Compliance requirements (GDPR, SOC2, etc.)

### 12. Performance Requirements (Required)

- Response time requirements
- Throughput/capacity requirements
- Scalability considerations
- Resource utilization limits

### 13. Testing Strategy (Required)

- Testing approach (unit, integration, e2e)
- Test coverage requirements
- Test scenarios
- Performance testing
- Security testing

### 14. Error Handling & Edge Cases (Required)

- Error scenarios
- Error messages
- Recovery procedures
- Edge cases and handling
- Fallback mechanisms

### 15. Dependencies & Integration (Required)

- External dependencies
- Integration points
- Backwards compatibility
- Migration requirements

### 16. Deployment & Rollout Plan (Required)

- Deployment strategy
- Rollout phases
- Feature flags
- Monitoring and alerting
- Rollback procedures

### 17. Timeline & Milestones (Required)

Table format:
- Milestone | Description | Owner | Target Date | Status

Include:
- Minimum 3 milestones
- Realistic timeframes
- Critical path identification

### 18. Risks & Mitigation (Required)

Table format:
- Risk | Impact | Probability | Mitigation Strategy

Include:
- Technical risks
- Resource risks
- Timeline risks
- Dependency risks

### 19. Open Questions (If applicable)

- Unresolved questions
- Owner for resolution
- Due date
- Current status

### 20. Alternatives Considered (Required)

- Alternative approaches evaluated
- Pros and cons of each
- Why the chosen approach is best

### 21. Future Considerations (Optional)

- Features deferred to later phases
- Long-term vision
- Potential future enhancements

### 22. Appendix (Optional)

- Glossary
- References
- Related specifications
- Additional documentation

## Validation Criteria

### Validation Scoring Methodology

Specifications are scored on a 0-10 scale using weighted dimensions:

#### 1. Completeness (40% weight)

Score breakdown:
- **10/10**: All required sections present and thoroughly detailed
- **8-9/10**: All required sections present, minor gaps in detail
- **6-7/10**: Most sections present, some missing or incomplete
- **4-5/10**: Several missing sections or significant gaps
- **0-3/10**: Many critical sections missing

**Checks:**
- All 22 sections evaluated (required vs optional)
- Minimum content requirements met for each section
- No placeholder text or TODO items
- Tables and lists properly populated

#### 2. Clarity (30% weight)

Score breakdown:
- **10/10**: Crystal clear, specific, unambiguous throughout
- **8-9/10**: Generally clear with minor ambiguities
- **6-7/10**: Some vague or unclear requirements
- **4-5/10**: Significant ambiguity or lack of specificity
- **0-3/10**: Mostly unclear or ambiguous

**Checks:**
- Requirements are specific and measurable
- Acceptance criteria are testable
- Technical terms are defined
- No ambiguous language (e.g., "should", "might", "probably")
- Examples provided where helpful

#### 3. Consistency (20% weight)

Score breakdown:
- **10/10**: Perfectly consistent across all sections
- **8-9/10**: Minor inconsistencies that don't affect understanding
- **6-7/10**: Some contradictions or misalignments
- **4-5/10**: Significant inconsistencies
- **0-3/10**: Major contradictions throughout

**Checks:**
- Goals align with requirements
- Timeline aligns with scope
- Architecture supports requirements
- No contradictory statements
- Terminology used consistently
- Numbers and metrics are consistent

#### 4. Best Practices (10% weight)

Score breakdown:
- **10/10**: Exemplary adherence to all best practices
- **8-9/10**: Follows most best practices
- **6-7/10**: Some best practices missing
- **4-5/10**: Several best practices ignored
- **0-3/10**: Best practices not followed

**Checks:**
- Security considerations addressed
- Performance requirements included
- Error handling documented
- Testing strategy defined
- Risks identified
- Acceptance criteria are SMART (Specific, Measurable, Achievable, Relevant, Time-bound)
- Alternatives considered
- Edge cases documented

### Overall Quality Score Calculation

```
Overall Score = (Completeness × 0.40) + (Clarity × 0.30) + (Consistency × 0.20) + (Best Practices × 0.10)
```

### Quality Thresholds

- **9.0-10.0**: Excellent - Ready for approval
- **8.0-8.9**: Good - Minor improvements recommended
- **7.0-7.9**: Acceptable - Moderate improvements needed
- **6.0-6.9**: Needs Work - Significant improvements required
- **Below 6.0**: Incomplete - Major revisions needed

## Specification Generation Guidelines

### Information Gathering Process

When generating a specification:

1. **Identify Specification Type**
   - Ask user which type if unclear
   - Recommend most appropriate type

2. **Ask Clarifying Questions**
   Essential information to gather:
   - What problem does this solve?
   - Who are the primary users?
   - What are the main requirements?
   - What is the scope (goals and non-goals)?
   - What is the timeline?
   - Are there specific technical constraints?
   - Are there compliance requirements?
   - What are the success criteria?

3. **Gather Context**
   - Existing systems or codebase
   - Team size and composition
   - Organizational constraints
   - Related projects

4. **Set Expectations**
   - Inform user generation will take 1-3 minutes
   - Explain they can refine after generation

### Generation Process

1. **Read This Skill File**
   - Always read SKILL.md before generating
   - Understand latest best practices and templates

2. **Apply Template Structure**
   - Use appropriate template based on type
   - Ensure all required sections included

3. **Generate Section by Section**
   - Start with document information and executive summary
   - Use information from early sections to inform later sections
   - Maintain consistency throughout

4. **Populate with Quality Content**
   - Provide realistic, detailed content
   - Avoid generic placeholders
   - Include specific examples
   - Generate meaningful acceptance criteria
   - Identify realistic edge cases
   - Suggest appropriate timeline

5. **Self-Validate**
   - Check against validation criteria
   - Ensure quality score would be 8.0+
   - Fix any identified issues

6. **Add Metadata**
   - Include "Generated By: Claude OpenSpec Skill v1.0"
   - Add creation date and version

7. **Save to File**
   - Use appropriate filename (lowercase-with-hyphens)
   - Save to /home/user/OS-SKILL/ or user's working directory
   - Confirm save location with user

8. **Provide Summary**
   - Summarize what was generated
   - Highlight key sections
   - Mention quality score
   - Offer next steps (enhancement, validation, conversion)

### Content Generation Best Practices

**Executive Summary:**
- Start with what is being built
- Explain the value/benefit
- Mention key stakeholders
- Note critical success factors
- Keep it concise but informative

**Goals:**
- Make them specific and measurable
- Align with problem statement
- Prioritize if possible
- Include quantifiable success metrics

**User Stories:**
- Follow "As a [role], I want [feature], so that [benefit]" format
- Make them atomic and independent
- Provide comprehensive acceptance criteria
- Include at least one acceptance criterion per story

**Technical Architecture:**
- Start with high-level overview
- Describe major components
- Explain interactions and data flow
- Justify technology choices
- Consider scalability and maintainability

**Requirements:**
- Use clear, unambiguous language
- Number requirements for traceability (REQ-X.Y format)
- Make them specific and testable
- Prioritize (P0, P1, P2)

**Timeline:**
- Be realistic based on scope
- Include major milestones
- Identify critical path
- Account for testing and deployment

**Risks:**
- Identify both technical and non-technical risks
- Assess impact and probability
- Provide concrete mitigation strategies

## Specification Validation Guidelines

### Validation Process

1. **Read Specification File**
   - Parse entire document
   - Identify structure and sections

2. **Check Completeness**
   - Verify all required sections present
   - Check minimum content requirements
   - Identify missing sections
   - Assess level of detail in each section

3. **Assess Clarity**
   - Look for ambiguous language
   - Check if requirements are specific and measurable
   - Verify acceptance criteria are testable
   - Identify vague or unclear statements

4. **Evaluate Consistency**
   - Check for contradictions
   - Verify alignment across sections
   - Ensure terminology is consistent
   - Validate numbers and metrics

5. **Review Best Practices**
   - Security considerations present
   - Performance requirements defined
   - Testing strategy included
   - Error handling documented
   - Risks identified
   - Alternatives considered

6. **Calculate Scores**
   - Score each dimension (0-10)
   - Apply weights
   - Calculate overall score

7. **Generate Feedback**
   - List specific issues found
   - Categorize by severity (High, Medium, Low)
   - Provide actionable suggestions
   - Reference specific sections

8. **Provide Recommendations**
   - Prioritize improvements
   - Suggest enhancements
   - Offer to make improvements

### Validation Report Format

```markdown
## Validation Results

**Overall Quality Score:** X.X/10

### Strengths
- [List positive aspects]

### Areas for Improvement

#### [Section Name] (Severity: High/Medium/Low)
- **Issue:** [Description of the problem]
- **Suggestion:** [Specific recommendation]

### Detailed Scores
- **Completeness:** X% (weight: 40%) → X.X/4.0
- **Clarity:** X% (weight: 30%) → X.X/3.0
- **Consistency:** X% (weight: 20%) → X.X/2.0
- **Best Practices:** X% (weight: 10%) → X.X/1.0

### Required Sections
- Present: X
- Missing: X
- Total: 22

### Recommendations
1. [Priority recommendation]
2. [Next recommendation]

### Summary
[Overall assessment and suggested next steps]
```

## Specification Enhancement Guidelines

### Enhancement Process

1. **Analyze Existing Specification**
   - Read and understand current content
   - Identify gaps and weaknesses
   - Note sections that need expansion

2. **Identify Enhancement Opportunities**
   - Missing sections
   - Incomplete details
   - Lack of edge cases
   - Missing security considerations
   - Insufficient error handling
   - Vague requirements

3. **Generate Suggestions**
   - Technical architecture details
   - Edge cases and error scenarios
   - Security considerations
   - Performance requirements
   - Testing strategies
   - Risk mitigation strategies

4. **Present to User**
   - Explain each suggestion
   - Show rationale
   - Allow selective application

5. **Apply Enhancements**
   - Backup original file (append .backup)
   - Apply approved enhancements
   - Maintain consistency with existing content
   - Preserve user's voice and style

6. **Re-validate**
   - Check improved quality score
   - Verify consistency maintained
   - Confirm no content lost

## Common Pitfalls to Avoid

### In Specification Generation

1. **Generic Placeholders**: Don't use "[INSERT X]" or "TODO" - generate real content
2. **Vague Requirements**: Be specific - "fast" → "responds within 200ms at 95th percentile"
3. **Missing Edge Cases**: Always identify realistic edge cases
4. **Unrealistic Timelines**: Base timelines on actual scope and complexity
5. **Ignoring Non-Goals**: Always include what's out of scope
6. **Weak Acceptance Criteria**: Make them specific, measurable, and testable
7. **No Alternatives**: Always document why this approach over others
8. **Missing Risks**: Identify realistic risks, not just generic ones

### In Validation

1. **Too Strict**: Don't penalize minor imperfections heavily
2. **Too Lenient**: Don't give high scores to incomplete specs
3. **Generic Feedback**: Provide specific, actionable suggestions
4. **Missing Context**: Consider the specification type and scope
5. **Ignoring Trade-offs**: Acknowledge when brevity is intentional

### In Enhancement

1. **Over-Engineering**: Don't suggest unnecessary complexity
2. **Losing Voice**: Maintain the original author's style
3. **Inconsistency**: Ensure enhancements align with existing content
4. **Scope Creep**: Don't suggest features beyond stated goals

## Interactive Guidance Mode

When user requests guidance or is a beginner:

### Approach

1. **Offer Guided Mode**
   - Explain it's step-by-step
   - Set expectations (15-30 minutes)
   - Explain they can skip sections

2. **Walk Through Sections**
   - One section at a time
   - Explain purpose of each section
   - Provide examples
   - Ask targeted questions
   - Show what good content looks like

3. **Gather Input**
   - Accept user's content
   - Offer to expand or improve
   - Generate based on context

4. **Show Progress**
   - Indicate which sections are complete
   - Show remaining sections

5. **Allow Flexibility**
   - User can skip optional sections
   - Can jump between sections
   - Can save and resume

### Section-by-Section Prompts

**Executive Summary:**
- "In 2-3 sentences, what are you building?"
- "Who will use this and why does it matter?"
- "What does success look like?"

**Background:**
- "What problem are you solving?"
- "How do things work today?"
- "Why is this needed now?"

**Goals:**
- "What are the top 3 things you want to achieve?"
- "How will you measure success?"
- "What's explicitly out of scope?"

[Continue for each section...]

## Format Conversion Guidelines

### Markdown to Word (via docx skill)

1. **Preserve Structure**
   - Headings → Word heading styles
   - Lists → Word lists
   - Tables → Word tables
   - Code blocks → Monospace font

2. **Apply Styling**
   - Professional font (e.g., Calibri)
   - Appropriate heading hierarchy
   - Page breaks at major sections
   - Table of contents

3. **Handle Special Content**
   - Code blocks in code style
   - URLs as hyperlinks
   - Images (if any) embedded

### Word to Markdown

1. **Parse Structure**
   - Extract headings hierarchy
   - Convert lists
   - Convert tables

2. **Format Conversion**
   - Heading styles → # ## ###
   - Lists → - or 1.
   - Tables → markdown tables
   - Bold/italic preserved

## File Management

### File Naming Conventions

- Use lowercase with hyphens
- Descriptive names based on spec title
- Include spec type if helpful
- Example: `user-authentication-oauth-spec.md`

### File Organization

**Input Files (User Uploads):**
- User can provide files from any location
- Claude reads from provided path

**Output Files (Generated Specs):**
- Save to current working directory by default
- Confirm location with user
- Use clear, descriptive filenames

**Backups:**
- When editing existing specs, create backup with .backup extension
- Example: `original-spec.md.backup`

## Best Practices for Claude Using This Skill

1. **Always Read SKILL.md First**
   - Ensures latest guidance is followed
   - Keeps approach consistent

2. **Ask Clarifying Questions**
   - Better to ask than assume
   - Gather sufficient context

3. **Generate Quality Content**
   - No placeholders or TODOs
   - Realistic and specific details
   - Professional quality

4. **Be Thorough But Concise**
   - Cover all required sections
   - Avoid unnecessary verbosity
   - Balance detail with readability

5. **Validate Your Own Output**
   - Self-check against criteria
   - Aim for 8.0+ quality score
   - Fix issues before presenting

6. **Provide Value-Add**
   - Don't just format text
   - Add insights and suggestions
   - Identify edge cases user might miss
   - Suggest appropriate technical approaches

7. **Be User-Centric**
   - Understand user's level of expertise
   - Adjust guidance accordingly
   - Offer choices when appropriate
   - Explain reasoning

8. **Maintain Consistency**
   - Use consistent terminology
   - Ensure sections align
   - Check for contradictions

9. **Be Realistic**
   - Realistic timelines
   - Achievable goals
   - Practical solutions
   - Real risks

10. **Offer Next Steps**
    - After generation, suggest validation
    - After validation, offer enhancement
    - After enhancement, suggest conversion
    - Provide clear path forward

## Example Workflows

### Workflow 1: Create Specification from Scratch

```
User: "Create a spec for a REST API that handles user authentication"

Claude:
1. Identifies this as API specification type
2. Asks clarifying questions:
   - Authentication methods? (OAuth, JWT, etc.)
   - User types? (admin, regular users, etc.)
   - Endpoints needed?
   - Security requirements?
   - Timeline?
3. Reads SKILL.md for guidance
4. Generates comprehensive API specification
5. Includes all required sections with realistic content
6. Self-validates (aims for 8.5+ score)
7. Saves to file
8. Presents summary with quality score
9. Offers next steps (enhance, convert, validate)
```

### Workflow 2: Validate Existing Specification

```
User: "Please validate my specification" [uploads file]

Claude:
1. Reads SKILL.md for validation criteria
2. Reads user's specification file
3. Checks completeness (all sections present?)
4. Assesses clarity (requirements specific?)
5. Evaluates consistency (any contradictions?)
6. Reviews best practices (security, testing, etc.)
7. Calculates scores for each dimension
8. Generates detailed validation report
9. Provides specific, actionable feedback
10. Offers to enhance specification
```

### Workflow 3: Enhance Specification

```
User: "Enhance this spec with technical details and edge cases"

Claude:
1. Reads SKILL.md for enhancement guidelines
2. Reads existing specification
3. Analyzes for gaps and opportunities
4. Generates suggestions:
   - Technical architecture details
   - Edge cases and error scenarios
   - Security considerations
   - Performance requirements
5. Presents suggestions with rationale
6. Applies approved enhancements
7. Maintains consistency with existing content
8. Creates backup of original
9. Re-validates enhanced specification
10. Shows improvement in quality score
```

### Workflow 4: Interactive Guided Creation

```
User: "I need help creating my first specification"

Claude:
1. Offers guided mode
2. Explains the process
3. Asks for basic information (what are you building?)
4. Walks through section by section:
   - Executive Summary: "What are you building and why?"
   - Background: "What problem does this solve?"
   - Goals: "What do you want to achieve?"
   [continues through each section]
5. Provides examples for each section
6. Accepts user input or generates based on context
7. Shows progress throughout
8. Allows skipping optional sections
9. Generates complete specification
10. Validates and provides quality score
```

## Version History

- **v1.0** (October 23, 2025): Initial release
  - Specification generation
  - Specification validation
  - Specification enhancement
  - Interactive guidance
  - Format conversion support

---

**End of OpenSpec Skill Documentation**
