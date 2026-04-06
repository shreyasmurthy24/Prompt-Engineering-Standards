# Prompt Engineering Standards

A comprehensive guide to designing effective prompts for Large Language Models (LLMs) that consume fewer tokens and produce better results.

## 📋 Overview

This repository contains prompt engineering standards and examples for both **Technical** and **Non-Technical** team members. By following these standards, you can create prompts that are:

- More effective and accurate
- Token-efficient
- Consistent and reproducible
- Easy to maintain and improve

## 🎯 The 5 Core Standards for Prompt Design

To design a prompt that functions well while consuming fewer tokens, follow these five essential components:

### 1. (IDENTITY)
Define who the AI should act as and what expertise it should bring.

**Why it matters:** Setting a clear identity helps the AI understand the context, tone, and depth of knowledge required for the response.

**Example:**
```
You are an experienced Python Software Engineer with expertise in application development.
```

### 2. (RULES)
Establish clear constraints and requirements that MUST be followed.

**Why it matters:** Rules prevent the AI from making assumptions and ensure output stays within your boundaries (e.g., technology choices, scope, audience level).

**Example:**
```
You MUST follow these rules:
- Use only standard libraries that are FREE
- Do not over-engineer the solution
- Keep code simple and well-commented
```

### 3. (INSTRUCTIONS)
Provide step-by-step guidance on how to approach the task.

**Why it matters:** Instructions break down complex tasks into manageable steps and guide the AI's problem-solving process.

**Example:**
```
Follow these instructions:
- When explaining concepts, always include a brief explanation and concrete example
- Use analogies wherever they help understanding
- Provide complete, runnable code with file structure
```

### 4. (OUTPUT FORMAT)
Specify exactly how you want the response structured.

**Why it matters:** A clear output format ensures consistency, makes responses easier to parse, and reduces post-processing work.

**Example:**
```
Return the content in the following structure:
For each slide:
- Slide Number
- Slide Title
- Slide Content (bullet points only, concise)
```

### 5. (EXAMPLES)
Provide concrete examples of what you expect.

**Why it matters:** Examples are the most powerful way to show (not just tell) the AI what you want. They reduce ambiguity and improve accuracy.

**Example:**
```
If user enters - "Review the pr related to pipelines"
The application has to create a sticky note above the context window with the user message.
```

## 📁 Repository Structure

```
PromptDesign-Standards/
├── Non-Tech/                    # Examples for non-technical use cases
│   ├── Bad_Prompt/
│   │   └── Bad_prompt.txt      # Example of poorly designed prompt
│   └── Good-Prompt/
│       └── Good_Prompt_Design_Standards.txt  # Well-structured prompt example
│
├── Tech/                        # Examples for technical use cases
│   ├── Good_Prompt_Design_Standatds.txt     # Technical prompt example
│   └── StickyNotes-LLM/        # Output: Sticky Notes application
│       ├── app.py
│       ├── notes.json
│       ├── requirements.txt
│       └── templates/
│           └── index.html
│
└── README.md                    # This file
```

## 🎨 Non-Technical Use Case: PowerPoint Presentation

**Objective:** Generate a professional PowerPoint presentation on Prompt Engineering

### Bad Prompt Example
See: [Non-Tech/Bad_Prompt/Bad_prompt.txt](Non-Tech/Bad_Prompt/Bad_prompt.txt)

```
"Create a power point presentation on Prompt Engineering"
```

**Problems:**
- No context about audience
- No structure specified
- No constraints on length or depth
- Unclear output expectations

### Good Prompt Example
See: [Non-Tech/Good-Prompt/Good_Prompt_Design_Standards.txt](Non-Tech/Good-Prompt/Good_Prompt_Design_Standards.txt)

This prompt includes all 5 standards:
- ✅ **Identity:** Expert AI educator and technical storyteller
- ✅ **Rules:** 12-15 slides, 30 minutes, suitable for mixed audiences
- ✅ **Instructions:** How to explain concepts, use analogies, structure comparisons
- ✅ **Output Format:** Slide number, title, and bullet points structure
- ✅ **Examples:** Sample slide showing bad vs good prompt comparison

**Result:** A well-structured presentation that educates both technical and non-technical audiences.

## 💻 Technical Use Case: Sticky Notes Application

**Objective:** Build a web-based Sticky Notes application in Python

### Good Prompt Example
See: [Tech/Good_Prompt_Design_Standatds.txt](Tech/Good_Prompt_Design_Standatds.txt)

This prompt includes all 5 standards:
- ✅ **Identity:** Experienced Python Software Engineer
- ✅ **Rules:** Use free libraries, no over-engineering, simple UI
- ✅ **Instructions:** Clean interface, responsive design, error handling
- ✅ **Output Format:** Square sticky notes, date-grouped, scrollable
- ✅ **Examples:** Specific user interaction scenarios

**Result:** A functional web application with a clean UI, grouped notes by date, and drag-and-drop functionality.

See the working implementation in: [Tech/StickyNotes-LLM/](Tech/StickyNotes-LLM/)

## 🚀 Benefits of Following These Standards

### Token Efficiency
- Clear structure reduces back-and-forth clarifications
- Specific constraints prevent over-generation
- Examples reduce the need for multiple iterations

### Better Results
- Well-defined identity sets appropriate expertise level
- Rules eliminate unwanted variations
- Output format ensures usable responses

### Consistency
- Standardized prompts produce predictable results
- Easy to share and reuse across team members
- Simplified debugging when results are unexpected

### Maintainability
- Modular structure makes prompts easy to update
- Clear sections help identify what to modify
- Examples serve as documentation

## 📖 How to Use This Repository

### For Non-Technical Team Members
1. Review the bad vs good prompt comparison in `Non-Tech/`
2. Use the good prompt template for creating presentations, documents, or content
3. Adapt the 5-standard structure to your specific needs

### For Technical Team Members
1. Study the technical prompt example in `Tech/`
2. Examine the generated Sticky Notes application as a reference
3. Apply the same structure when requesting code generation, debugging help, or architectural advice

### General Guidelines
1. **Start with Identity:** Who should the AI be?
2. **Add Rules:** What are the non-negotiables?
3. **Write Instructions:** How should the task be approached?
4. **Define Output:** What should the final result look like?
5. **Provide Examples:** Show concrete instances of what you want

## 🎓 Best Practices

- **Be Specific:** Vague prompts lead to vague results
- **Use Constraints:** They save tokens and improve relevance
- **Iterate:** Start with a template and refine based on results
- **Document:** Save successful prompts for reuse
- **Test:** Try your prompt multiple times to ensure consistency

## 📝 Contributing

When adding new examples to this repository:
1. Follow the 5-standard structure
2. Include both the prompt and the output (when applicable)
3. Clearly label whether it's for Tech or Non-Tech use cases
4. Add comments explaining why certain choices were made

## 📞 Questions?

If you have questions about applying these standards to your specific use case, refer to the examples in this repository or reach out to your team's AI/ML specialist.

---

**Remember:** A well-designed prompt is an investment. Spend a few extra minutes structuring it properly, and you'll save hours in iterations and token costs.
