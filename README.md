# Contribution 1: Bug: Mutation CheckoutCustomerAttach should not throw error when reattaching the same user #12037

**Contribution Number:** 1  
**Student:** Ricardo Mejia 
**Issue:** https://github.com/saleor/saleor/issues/12037
**Status:** Phase I Complete



## Why I Chose This Issue

I chose this issue because I genuinely enjoy building and testing APIs. During my undergrad I led the backend development of a multi-salon marketplace platform where I designed and tested over 45 REST API endpoints using Flask and SQLAlchemy — so debugging unexpected API behavior is something I'm comfortable with and find interesting.
This bug involves a GraphQL mutation returning an incorrect error when an authenticated user tries to re-attach themselves to a checkout they're already attached to. It's a clear, well-scoped fix that I can reason about without needing deep domain knowledge of the entire Saleor codebase, while also giving me the opportunity to learn Django-based GraphQL patterns for the first time.
---

## Understanding the Issue

### Problem Description
The CheckoutCustomerAttach mutation throws a permission error when an authenticated user tries to attach themselves to a checkout they're already attached to.

### Expected Behavior

The mutation should return success when the same customer is re-attached to their own checkout.

### Current Behavior

The API throws a GraphQL permission denied error instead of returning success.

### Affected Components

saleor/graphql/checkout/mutations.py  specifically the CheckoutCustomerAttach mutation logic

---

## Reproduction Process

### Environment Setup

[Notes on setting up your local development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
