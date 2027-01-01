---
title: "工作流模式"
slug: "docs/agents/workflows"
original: "https://ai-sdk.dev/docs/agents/workflows"
sourceHash: "eab5b7ce8135ef35e84902429047462e25bfb78d70a020c01d6bb8cf573ecbb0"
---

将[概述](/zh-doc-ai-sdk/docs/agents/overview/)中的基础构件与以下模式结合，可以使 Agent 更具结构性和可靠性：

- [顺序处理](#sequential-processing-chains)：按顺序执行步骤。
- [并行处理](#parallel-processing)：同时运行独立任务。
- [评估与反馈循环](#evaluator-optimizer)：检查结果并迭代改进。
- [编排](#orchestrator-worker)：协调多个组件。
- [路由](#routing)：根据上下文引导工作流向不同路径。

## 选择适合的方式 {#choose-your-approach}

考虑以下关键因素：

- **灵活性与控制力**：LLM 需要多大的自由度，你又需要多严格地约束它的行动？
- **容错能力**：在你的使用场景下，错误会产生什么后果？
- **成本考量**：越复杂的系统通常意味着更多 LLM 调用和更高成本。
- **维护**：简单的架构更容易调试和修改。

**从能够满足需求的最简单方案开始**。仅在有以下需求时引入额外的复杂性：

1. 将任务拆解为清晰的步骤。
2. 为特定能力添加工具。
3. 实现用于质量控制的反馈循环。
4. 为复杂工作流引入多个 Agent。

下面通过示例看看这些模式如何运作。

## 模式与示例 {#patterns-with-examples}

这些模式改编自 [Anthropic 关于构建有效 Agent 的指南](https://www.anthropic.com/research/building-effective-agents)，是可以组合成完整工作流的基础构件。每种模式负责处理任务执行的特定方面。仔细组合这些模式，就能为复杂问题构建可靠的解决方案。

## 顺序处理（链式处理） {#sequential-processing-chains}

最简单的工作流模式是按预定义顺序执行步骤。每个步骤的输出成为下一步的输入，形成清晰的操作链。对于处理顺序明确的任务，例如内容生成流水线或数据转换流程，可以使用这种模式。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

async function generateMarketingCopy(input: string) {
  const model = "anthropic/claude-sonnet-5.5";

  // First step: Generate marketing copy
  const { text: copy } = await generateText({
    model,
    prompt: `Write persuasive marketing copy for: ${input}. Focus on benefits and emotional appeal.`,
  });

  // Perform quality check on copy
  const { output: qualityMetrics } = await generateText({
    model,
    output: Output.object({
      schema: z.object({
        hasCallToAction: z.boolean(),
        emotionalAppeal: z.number().min(1).max(10),
        clarity: z.number().min(1).max(10),
      }),
    }),
    prompt: `Evaluate this marketing copy for:
    1. Presence of call to action (true/false)
    2. Emotional appeal (1-10)
    3. Clarity (1-10)

    Copy to evaluate: ${copy}`,
  });

  // If quality check fails, regenerate with more specific instructions
  if (
    !qualityMetrics.hasCallToAction ||
    qualityMetrics.emotionalAppeal < 7 ||
    qualityMetrics.clarity < 7
  ) {
    const { text: improvedCopy } = await generateText({
      model,
      prompt: `Rewrite this marketing copy with:
      ${!qualityMetrics.hasCallToAction ? '- A clear call to action' : ''}
      ${qualityMetrics.emotionalAppeal < 7 ? '- Stronger emotional appeal' : ''}
      ${qualityMetrics.clarity < 7 ? '- Improved clarity and directness' : ''}

      Original copy: ${copy}`,
    });
    return { copy: improvedCopy, qualityMetrics };
  }

  return { copy, qualityMetrics };
}
```

## 路由 {#routing}

在这种模式中，由模型根据上下文和中间结果决定工作流采用哪条路径。模型充当智能路由器，引导执行流在工作流的不同分支之间选择。这适用于输入类型多样，需要采用不同处理方式的场景。在下面的示例中，第一次 LLM 调用的结果决定第二次调用的模型规模和系统提示词。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

async function handleCustomerQuery(query: string) {
  const model = "anthropic/claude-sonnet-5.5";

  // First step: Classify the query type
  const { output: classification } = await generateText({
    model,
    output: Output.object({
      schema: z.object({
        reasoning: z.string(),
        type: z.enum(['general', 'refund', 'technical']),
        complexity: z.enum(['simple', 'complex']),
      }),
    }),
    prompt: `Classify this customer query:
    ${query}

    Determine:
    1. Query type (general, refund, or technical)
    2. Complexity (simple or complex)
    3. Brief reasoning for classification`,
  });

  // Route based on classification
  // Set model and system prompt based on query type and complexity
  const { text: response } = await generateText({
    model:
      classification.complexity === 'simple'
        ? 'openai/gpt-6-luna'
        : 'openai/gpt-6-astra',
    instructions: {
      general:
        'You are an expert customer service agent handling general inquiries.',
      refund:
        'You are a customer service agent specializing in refund requests. Follow company policy and collect necessary information.',
      technical:
        'You are a technical support specialist with deep product knowledge. Focus on clear step-by-step troubleshooting.',
    }[classification.type],
    prompt: query,
  });

  return { response, classification };
}
```

## 并行处理 {#parallel-processing}

将任务拆解为彼此独立、可以同时执行的子任务。通过并行执行提高效率，同时保留结构化工作流的优势。例如，同时分析多个文档，或者并发处理同一输入的不同方面（如代码评审）。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

// Example: Parallel code review with multiple specialized reviewers
async function parallelCodeReview(code: string) {
  const model = "anthropic/claude-sonnet-5.5";

  // Run parallel reviews
  const [securityReview, performanceReview, maintainabilityReview] =
    await Promise.all([
      generateText({
        model,
        instructions:
          'You are an expert in code security. Focus on identifying security vulnerabilities, injection risks, and authentication issues.',
        output: Output.object({
          schema: z.object({
            vulnerabilities: z.array(z.string()),
            riskLevel: z.enum(['low', 'medium', 'high']),
            suggestions: z.array(z.string()),
          }),
        }),
        prompt: `Review this code:
      ${code}`,
      }),

      generateText({
        model,
        instructions:
          'You are an expert in code performance. Focus on identifying performance bottlenecks, memory leaks, and optimization opportunities.',
        output: Output.object({
          schema: z.object({
            issues: z.array(z.string()),
            impact: z.enum(['low', 'medium', 'high']),
            optimizations: z.array(z.string()),
          }),
        }),
        prompt: `Review this code:
      ${code}`,
      }),

      generateText({
        model,
        instructions:
          'You are an expert in code quality. Focus on code structure, readability, and adherence to best practices.',
        output: Output.object({
          schema: z.object({
            concerns: z.array(z.string()),
            qualityScore: z.number().min(1).max(10),
            recommendations: z.array(z.string()),
          }),
        }),
        prompt: `Review this code:
      ${code}`,
      }),
    ]);

  const reviews = [
    { ...securityReview.output, type: 'security' },
    { ...performanceReview.output, type: 'performance' },
    { ...maintainabilityReview.output, type: 'maintainability' },
  ];

  // Aggregate results using another model instance
  const { text: summary } = await generateText({
    model,
    instructions: 'You are a technical lead summarizing multiple code reviews.',
    prompt: `Synthesize these code review results into a concise summary with key actions:
    ${JSON.stringify(reviews, null, 2)}`,
  });

  return { reviews, summary };
}
```

## 编排器与工作者（Orchestrator-Worker） {#orchestrator-worker}

主模型（编排器）协调各个专业工作者的执行。每个工作者针对一个特定子任务进行优化，而编排器维护整体上下文，并确保结果协调一致。这种模式尤其适合需要不同类型专业知识或处理方式的复杂任务。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

async function implementFeature(featureRequest: string) {
  // Orchestrator: Plan the implementation
  const { output: implementationPlan } = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    output: Output.object({
      schema: z.object({
        files: z.array(
          z.object({
            purpose: z.string(),
            filePath: z.string(),
            changeType: z.enum(['create', 'modify', 'delete']),
          }),
        ),
        estimatedComplexity: z.enum(['low', 'medium', 'high']),
      }),
    }),
    instructions:
      'You are a senior software architect planning feature implementations.',
    prompt: `Analyze this feature request and create an implementation plan:
    ${featureRequest}`,
  });

  // Workers: Execute the planned changes
  const fileChanges = await Promise.all(
    implementationPlan.files.map(async file => {
      // Each worker is specialized for the type of change
      const workerSystemPrompt = {
        create:
          'You are an expert at implementing new files following best practices and project patterns.',
        modify:
          'You are an expert at modifying existing code while maintaining consistency and avoiding regressions.',
        delete:
          'You are an expert at safely removing code while ensuring no breaking changes.',
      }[file.changeType];

      const { output: change } = await generateText({
        model: "anthropic/claude-sonnet-5.5",
        output: Output.object({
          schema: z.object({
            explanation: z.string(),
            code: z.string(),
          }),
        }),
        instructions: workerSystemPrompt,
        prompt: `Implement the changes for ${file.filePath} to support:
        ${file.purpose}

        Consider the overall feature context:
        ${featureRequest}`,
      });

      return {
        file,
        implementation: change,
      };
    }),
  );

  return {
    plan: implementationPlan,
    changes: fileChanges,
  };
}
```

## 评估器与优化器（Evaluator-Optimizer） {#evaluator-optimizer}

通过专门的评估步骤检查中间结果，为工作流添加质量控制。根据评估结果，工作流可以继续执行、调整参数后重试，或采取纠正措施。这样便形成了具备自我改进与错误恢复能力的健壮工作流。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

async function translateWithFeedback(text: string, targetLanguage: string) {
  let currentTranslation = '';
  let iterations = 0;
  const MAX_ITERATIONS = 3;

  // Initial translation
  const { text: translation } = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    instructions: 'You are an expert literary translator.',
    prompt: `Translate this text to ${targetLanguage}, preserving tone and cultural nuances:
    ${text}`,
  });

  currentTranslation = translation;

  // Evaluation-optimization loop
  while (iterations < MAX_ITERATIONS) {
    // Evaluate current translation
    const { output: evaluation } = await generateText({
      model: "anthropic/claude-sonnet-5.5",
      output: Output.object({
        schema: z.object({
          qualityScore: z.number().min(1).max(10),
          preservesTone: z.boolean(),
          preservesNuance: z.boolean(),
          culturallyAccurate: z.boolean(),
          specificIssues: z.array(z.string()),
          improvementSuggestions: z.array(z.string()),
        }),
      }),
      instructions: 'You are an expert in evaluating literary translations.',
      prompt: `Evaluate this translation:

      Original: ${text}
      Translation: ${currentTranslation}

      Consider:
      1. Overall quality
      2. Preservation of tone
      3. Preservation of nuance
      4. Cultural accuracy`,
    });

    // Check if quality meets threshold
    if (
      evaluation.qualityScore >= 8 &&
      evaluation.preservesTone &&
      evaluation.preservesNuance &&
      evaluation.culturallyAccurate
    ) {
      break;
    }

    // Generate improved translation based on feedback
    const { text: improvedTranslation } = await generateText({
      model: "anthropic/claude-sonnet-5.5",
      instructions: 'You are an expert literary translator.',
      prompt: `Improve this translation based on the following feedback:
      ${evaluation.specificIssues.join('\n')}
      ${evaluation.improvementSuggestions.join('\n')}

      Original: ${text}
      Current Translation: ${currentTranslation}`,
    });

    currentTranslation = improvedTranslation;
    iterations++;
  }

  return {
    finalTranslation: currentTranslation,
    iterationsRequired: iterations,
  };
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [配置调用选项](/zh-doc-ai-sdk/docs/agents/configuring-call-options/)：传入类型安全的运行时输入，动态配置 Agent 行为。
- [记忆](/zh-doc-ai-sdk/docs/agents/memory/)：利用供应商定义的工具、记忆供应商或自定义工具为 Agent 添加持久记忆。
- [基于策略的工具审批](/zh-doc-ai-sdk/docs/agents/policy-tool-approvals/)：利用 `@ai-sdk/policy-opa` 和 Open Policy Agent 编写工具授权规则。
- [子 Agent](/zh-doc-ai-sdk/docs/agents/subagents/)：将上下文密集的任务委托给专业子 Agent，让主 Agent 保持专注。
