# Research Background

TruLex builds on recent research combining symbolic systems with neural language models.

## Inspiration from Story Generation Research

This project was inspired by the paper ["Guiding and Diversifying LLM-Based Story Generation via Answer Set Programming"](https://arxiv.org/pdf/2406.00554) by Wang and Kreminski. While that research focused on using ASP to create diverse fictional stories, TruLex adapts this approach for legal contexts with a focus on factual accuracy rather than creative diversity.

## Why ASP + LLM for Legal Narratives?

Traditional LLMs tend to generate narratives based on probabilistic patterns learned during training. This can lead to:

1. Unnecessary creative embellishments
2. Omission of key legal elements
3. Inconsistent narrative structures
4. Inclusion of fictional details

By using ASP to guide the generation process, TruLex ensures that narratives:

1. Follow optimal legal reasoning patterns
2. Include all necessary factual elements
3. Maintain consistent structure
4. Avoid fictional embellishments

## The Fact-Centeredness Index (FCI)

Our novel FCI metric quantifies the factual accuracy of generated narratives:

**FCI = (FA × 0.4) + (LR × 0.4) + ((1-ER) × 0.2)**

Where:
- **FA** = Factual Adherence (0-1)
- **LR** = Legal Relevance (0-1)
- **ER** = Embellishment Ratio (0-1)

This allows for objective comparison between different narrative generation approaches.