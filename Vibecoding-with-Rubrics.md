# Vibecoding with Rubrics

Vibecoding with rubrics is a structured approach to evaluating and improving documentation quality in software projects. This page explains how to use ContextCraft to implement vibecoding assessments and leverage rubrics for consistent documentation evaluation.

## What is Vibecoding?

Vibecoding is a qualitative assessment methodology that combines objective criteria with subjective evaluation to create a comprehensive understanding of documentation quality. When paired with well-defined rubrics, vibecoding provides:

1. Consistent evaluation frameworks
2. Clear quality benchmarks
3. Actionable improvement paths
4. Standardized documentation processes

## The Documentation Evaluation Rubric

Below is a comprehensive rubric for evaluating documentation quality across eight key categories. Each category is rated on a scale from A (Excellent) to F (Failing):

| Category                       | Grade A (Excellent)                                                                                                                               | Grade B (Good)                                                                                                                                          | Grade C (Fair)                                                                                                                                          | Grade D (Needs Improvement)                                                                                             | Grade E (Poor)                                                                                                                              | Grade F (Failing)                                                                                                                            |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Installation and Setup**  | Comprehensive, clear, step-by-step instructions for all supported platforms (if applicable). Covers prerequisites, download, installation, and initial launch flawlessly. Addresses potential setup issues proactively. | Clear instructions covering main installation path. Minor ambiguities might exist for edge cases or less common platforms. Prerequisites are listed.        | Basic installation steps are present but may lack detail or clarity for some users. Prerequisites might be unclear or missing.                        | Instructions are incomplete, confusing, or contain errors making setup difficult. Key steps or prerequisites are missing.                    | Instructions are significantly flawed, leading to installation failures or major confusion. Very difficult to follow.                           | Installation/setup instructions are missing entirely or are fundamentally incorrect and unusable.                                            |
| **2. UI and Workflow**         | Thorough walkthrough of the entire user interface (file tree, selection controls, action buttons). Explains the core workflow of selecting files and generating context intuitively with clear visuals (screenshots/GIFs). | Good overview of the UI and main workflow. Most common actions are explained well. Some less frequent interactions might lack detail. Visuals are present. | Basic UI elements are identified, and the core workflow is described, but steps may be unclear or visuals lacking. Assumes significant user intuition. | UI elements are mentioned, but their function or the workflow is poorly explained or confusing. Significant gaps in explaining how to use the app. | Major UI components or core workflow steps are omitted or described inaccurately. Very difficult to understand basic operation.                | Explanation of the UI and workflow is missing, completely inaccurate, or incomprehensible.                                                  |
| **3. Configuration Options**   | Detailed explanation of all configuration options (e.g., Ignore Patterns syntax/scope, Output Formats). Provides clear examples and explains the impact of each option on the final output. Addresses global vs. local patterns clearly. | Good explanation of configuration options with basic examples. Covers the main purpose of ignore patterns and output formats. Minor details might be missed. | Mentions configuration options but explanations are superficial or lack examples. The distinction between global/local patterns might be unclear.   | Configuration options are listed but poorly explained or lack practical examples. Difficult to understand how to configure the app effectively. | Significant configuration options are missing, or explanations are inaccurate/confusing. Configuration is effectively impossible based on docs. | Configuration options are not documented, or the documentation is entirely misleading.                                                       |
| **4. Context Optimization**    | Exceptionally clear explanation of code compression, comment removal (incl. docstring option), and token counting features. Details *why* these are crucial for AI context, potential trade-offs, and provides best-practice examples. | Good explanation of optimization features, covering their purpose and basic usage (e.g., enabling/disabling). May lack depth on trade-offs or nuanced use. | Mentions optimization features but explanation lacks clarity on the benefits for AI prompting or how to use them effectively.                     | Optimization features are mentioned but poorly explained, confusing, or lack practical guidance. Purpose remains unclear.                   | Optimization features described with significant inaccuracies or critical omissions. Very difficult to understand or use these features.        | Context optimization features (compression, comments, tokens) are completely missing or fundamentally misrepresented.                         |
| **5. Guidance on Effective AI Prompting** | Provides excellent, specific advice on leveraging the app's features (context selection, optimization) for effective AI prompts. Includes examples tailored to common coding tasks (review, generation, debugging). Connects tool usage to prompt quality. | Offers good general advice on structuring prompts using the tool's context, with some relevant examples. May not fully link specific features (like compression) to prompt outcomes. | Basic, generic prompting advice is present but lacks specific connection to the app's unique capabilities or context generation workflow.        | Prompting advice is minimal, vague, or potentially misleading in the context of the tool. Fails to guide users on using the generated output. | Guidance is present but confusing, inaccurate, or irrelevant to using the context generated by this specific application.                  | No guidance is provided on how to effectively use the generated context for AI prompting, defeating a core purpose of the application.           |
| **6. Clarity and Language**    | Writing is exceptionally clear, concise, and precise. Uses appropriate terminology consistently. Free of grammatical errors and typos. Language is perfectly suited for the target developer audience.             | Writing is clear and generally easy to understand. Uses mostly appropriate terminology. Minimal grammatical errors or typos are present.              | Writing is mostly understandable but may contain jargon, awkward phrasing, or minor inconsistencies. Some grammatical errors/typos noticeable.   | Writing is often unclear, verbose, or ambiguous. Contains noticeable grammatical errors or typos that hinder understanding.                 | Writing is very difficult to understand due to poor clarity, incorrect terminology, and frequent errors.                                  | Writing is incomprehensible, filled with errors, or completely inappropriate for the audience.                                               |
| **7. Structure and Navigation** | Documentation is logically structured with a clear hierarchy (e.g., ToC, sections). Navigation is intuitive and efficient. Information is easy to find via search or browsing. Cross-references are used effectively. | Good structure and organization. Navigation is mostly clear. Information can generally be found with reasonable effort. Some cross-references exist. | Basic structure is present, but organization may be inconsistent or navigation slightly confusing. Finding specific information may take some time. | Structure is illogical or inconsistent. Navigation is difficult, and finding information requires significant effort. Search may be ineffective. | Lack of clear structure or navigation. Information is scattered and very hard to locate. Effectively unusable for quick reference.           | No discernible structure or navigation. A chaotic collection of information or completely disorganized.                                      |
| **8. Completeness and Accuracy** | Documentation covers all application features, configuration options, and common use cases thoroughly and accurately. Information is up-to-date with the current application version. Edge cases are considered. | Covers most major features and options accurately. Minor features or specific configurations might be omitted or lack detail. Mostly up-to-date.    | Covers core features but may have noticeable gaps in coverage or minor inaccuracies. May be slightly outdated.                                  | Significant features or options are missing, or the information provided contains notable inaccuracies. Clearly outdated in parts.             | Documentation is severely incomplete, inaccurate, or significantly outdated. Provides a misleading view of the application.                   | Documentation is fundamentally incomplete or inaccurate, rendering it useless or harmful.                                                      |

## Using ContextCraft for Documentation Assessment

ContextCraft can assist in the vibecoding assessment process in several ways:

### 1. Documentation Aggregation

Use ContextCraft to collect and organize documentation files:

1. Select relevant documentation files (markdown, text, etc.)
2. Use the file tree visualization to understand documentation structure
3. Apply comment preservation to maintain inline documentation
4. Generate a comprehensive view of your documentation corpus

### 2. Assessment Workflow

Implement a systematic assessment workflow:

1. **Preparation**:
   - Select documentation files to evaluate
   - Include the rubric as a reference file
   - Add configuration files that affect documentation

2. **Organization**:
   - Group documentation by category (installation, UI, configuration, etc.)
   - Include related code files for context where needed
   - Use file tree mode to visualize documentation hierarchy

3. **Analysis**:
   - Add custom instructions specifying assessment goals
   - Request specific feedback on documentation quality
   - Ask for ratings based on the rubric categories

### 3. Rubric Application

When applying the rubric to your documentation:

1. **Select Representative Files**:
   - Include a diverse sample of documentation files
   - Prioritize user-facing documentation
   - Include both overview and detailed documentation

2. **Configure Output**:
   - Use markdown format for readability
   - Disable code compression for documentation files
   - Preserve comments and docstrings

3. **Frame Your Instructions**:
   - Request assessment against specific rubric categories
   - Ask for concrete examples of strengths and weaknesses
   - Request actionable improvement suggestions

## Best Practices for Documentation Assessment

### Focus Areas for Documentation Quality

When evaluating documentation with ContextCraft and the rubric, focus on:

1. **Comprehensiveness**: Does the documentation cover all features?
2. **Accuracy**: Is the information correct and up-to-date?
3. **Clarity**: Is the documentation easy to understand?
4. **Structure**: Is the information logically organized?
5. **Accessibility**: Can users find what they need quickly?
6. **Context**: Does the documentation explain the "why" behind features?
7. **Examples**: Are practical examples provided?
8. **Consistency**: Is terminology and formatting consistent?

### Implementing Improvements

After assessment, use ContextCraft to implement improvements:

1. **Prioritization**:
   - Address F and E grade areas first
   - Focus on Installation and UI documentation as high-priority
   - Tackle Context Optimization documentation for unique value

2. **Iteration**:
   - Make targeted improvements to specific sections
   - Reassess using the same rubric for consistency
   - Track progress across rubric categories

3. **Standardization**:
   - Develop documentation templates based on A-grade examples
   - Create style guides for consistency
   - Implement automated documentation checks

## Integration with Development Workflow

Incorporate documentation assessment into your development process:

1. **Pre-Release Check**:
   - Assess documentation before major releases
   - Ensure new features are properly documented
   - Verify installation instructions match the current version

2. **Continuous Improvement**:
   - Schedule regular documentation reviews
   - Assign owners to different documentation sections
   - Set goals for improving specific rubric categories

3. **Feedback Loop**:
   - Collect user feedback on documentation
   - Identify common user questions as documentation gaps
   - Update assessment priorities based on user needs

## Example Assessment Query

When using ContextCraft to assess documentation, here's an example custom instruction:

```
Please evaluate the attached documentation files against the documentation quality rubric provided.
Focus specifically on the Installation Guide and UI/Workflow sections.
For each rubric category:
1. Assign a letter grade (A-F)
2. Provide specific examples supporting your assessment
3. Suggest 2-3 concrete improvements to raise the grade by one level
4. Identify any critical gaps that should be addressed immediately
```

This structured approach will help generate actionable feedback based on the vibecoding rubric.

---

**Related Topics**:
- [Documentation Style Guide](./Documentation-Style-Guide)
- [Contributing to Documentation](./Contributing-to-Documentation)
- [Custom Instructions](./Custom-Instructions) 