# TruLex System Architecture

TruLex implements a neurosymbolic architecture that combines Answer Set Programming (ASP) with Large Language Models to generate fact-centered legal narratives.

## Component Overview

[Insert architecture diagram here when available]

### Key Components

1. **ASP Engine**
   - Processes legal constraints and narrative functions
   - Generates valid narrative outlines
   - Ensures legal soundness of structure

2. **LLM Integration**
   - Translates ASP outlines to natural language
   - Maintains factual accuracy
   - Provides persuasive phrasing

3. **Evaluation System**
   - Calculates Fact-Centeredness Index (FCI)
   - Measures factual adherence, legal relevance, and embellishment

## Fact-Narrative Bonding

A critical feature of TruLex is its ability to enforce strict connections between provided tenant facts and generated narrative sentences. Unlike creative storytelling, legal narratives must maintain factual integrity.

### Constraint Design Philosophy

TruLex uses a minimal but effective set of ASP constraints to ensure fact-centered narratives:

- Our constraint system requires only ~15 core constraints, each typically 2-3 lines of ASP code
- Constraints don't need to prevent every possible narrative issue—only those an LLM cannot reasonably "write around"
- The system is iteratively refined through testing to identify which constraints are truly necessary

### Example Constraints for Fact Adherence

```prolog
% Require explicit mention of income amount in income description
:- paragraph_performs_func(P, describe_income_source), 
   tenant_fact(income_amount, Amount),
   not narrative_includes(P, Amount).

% Ensure medical hardships are quantified with expense amounts
:- paragraph_performs_func(P1, describe_medical_hardship),
   paragraph_performs_func(P2, quantify_essential_expenses),
   P2 > P1,
   tenant_fact(medical_expense, Expense),
   not narrative_includes(P2, Expense).

% Prohibit unsubstantiated hardship claims
:- narrative_includes(P, hardship_type(H)),
   not tenant_fact(hardship_type, H).

## Data Flow

1. Tenant information is collected as input
2. ASP generates multiple valid narrative structures
3. Optimal structure is selected based on tenant circumstances
4. LLM expands structure into complete narrative
5. Evaluation metrics assess narrative quality

## Technical Implementation

See the [Developer Documentation](Developer-Documentation) for implementation details.