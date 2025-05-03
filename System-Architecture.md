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

## Data Flow

1. Tenant information is collected as input
2. ASP generates multiple valid narrative structures
3. Optimal structure is selected based on tenant circumstances
4. LLM expands structure into complete narrative
5. Evaluation metrics assess narrative quality

## Technical Implementation

See the [Developer Documentation](Developer-Documentation) for implementation details.