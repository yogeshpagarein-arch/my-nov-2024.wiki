# Development Session Notes

## Gen AI Ops Challenges

### Technical Issues Encountered
- **Multiple Engineers** working on same codebase
- **Struggle with Prompting** - getting AI to understand requirements
- **Varying Output** - inconsistent AI responses
  - Consistent approach needed
  - Accurate results required

### Operational Concerns
- **Model Selection & Validation** - choosing right AI models
- **Observing in Production** - monitoring AI behavior in live systems
- **Human Validation & Feedback** - quality control and oversight
- **Team Skills & Practices** - upskilling and best practices
- **Simple Feedback Loops to Improve** - continuous improvement cycles

## Data Processing & Testing Strategy

### Data Flow Architecture
```
Source Data → [Validation] → [Processing] → Test Cases
    ↓              ↓            ↓           ↓
No Validated    Just         API       Unit Tests
  Data         Generate      ↓         (Lived Promised)
               ↓           Prompt
             API           
             TY            
```

### Testing Approach
- **Unit Tests** with lived promises
- **API Testing** through prompt generation
- **Data Validation** at multiple stages
- **Test Cases** derived from processed data

### Error Handling
- Handle cases with **no validated data**
- Implement **just generate** fallback
- **API TY** (API Thank You) confirmation pattern

## Key Takeaways

1. **Consistency is Critical** - Need standardized approaches across team
2. **Validation at Every Stage** - Data, model output, and final results
3. **Human Oversight Required** - AI cannot be fully autonomous
4. **Feedback Loops Essential** - Continuous improvement mechanism
5. **Team Skills Development** - Ongoing training and practice needed

## Action Items

- [ ] Establish consistent prompting patterns
- [ ] Implement data validation checkpoints
- [ ] Set up production monitoring for AI components
- [ ] Create feedback collection mechanism
- [ ] Develop team training materials
- [ ] Build simple improvement feedback loops

---
*Notes created from development whiteboard session - October 9, 2025*