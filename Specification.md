**Three-doc process from Kiro**

https://kiro.dev/docs/specs/concepts/

撰写Specification（规范）给AI时，需遵循结构化设计，明确目标、任务和评估标准。以下是关键要点：

角色与任务定义
首先需设定AI扮演的角色（如商务邮件撰写者、餐厅主理人等），并明确具体任务（如撰写邮件、设计菜单）。通过角色定位可约束AI的自主决策范围，避免生成无关内容。 ‌

结构化文档设计
将需求拆分为三个核心文档：

* ‌requirements.md‌：使用EARS语法（Easy Approach to Requirements Syntax）明确需求，消除表述模糊性。

> WHEN [condition/event]
>> 	THE SYSTEM SHALL [expected behavior]
* ‌design.md‌：描述系统架构和设计逻辑，例如菜单需包含主菜、饮料和小吃分类，并标注价格。 ‌
* ‌tasks.md‌：制定实施计划，如邮件需包含成本收益分析、战略重要性说明等结构化内容。 ‌

规范工程师思维
未来编程核心是“规范工程师”，而非传统提示词工程师。规范需具备可执行性，例如通过.kiro目录管理文档，确保开发过程可迭代。 ‌

评估与迭代
建立可量化评估标准，如邮件需满足查重率低于20%、AIGC率低于30%。通过反馈优化规范，形成“一次编写，处处运行”的闭环。

***

**Two-doc development process**

https://brianchambers.substack.com/p/chamber-of-tech-secrets-54-spec-driven

<img width="760" height="1348" alt="image" src="https://github.com/user-attachments/assets/fee26da5-4e38-4d6b-b6c9-1f1004315b15" />

* architecture.md的架构文档，描述了软件的功能和总体架构，包括了数据库表设计、API设计、使用的组件等等技术细节，甚至确定了代码的目录结构。这个文档可以完全自己写，但是如果你对项目的具体细节还没有想清楚，可以让LLM来帮你完成这个文档的框架，然后再根据自己的需求去扩充或者修改。
* tasks.md的文档，把开发过程分解成一个一个任务。这个文档由LLM来完成，在提示词中要LLM注意task的大小粒度和先后顺序

接下来，开发流程就进入了一个循环。在每一步，把architecture.md文档，和当前任务的描述放入Context，让Agent理解这个任务，并完成开发工作。结束以后，把这个任务的代码commit一下，也可以review一下LLM生成的代码。没有问题就进入下一个任务。作者使用了Claude Code做开发的Agent，同时用VSCode来review代码。在一个任务完成以后，可以用Claude 的clear命令清空一下Context，保证Context有足够的空间容纳下一个任务的工作。作者在开发流程中，为了稳妥起见，每隔3-4个任务，就让LLM做一次Code Review；当整个项目完成以后，自己再亲自Review整个项目的代码。
***

总结出如下经验教训：
* 清晰明确的描述非常关键。无论在产生文档的过程，还是在AI编码的阶段，能让AI清楚理解你的意思，就能少走很多弯路。此外，[一定要用英文写提示词](https://www.zhihu.com/pin/1931501978455893373)。随着Spec开发流程的流行，会有很多人分享自己的Spec，学习这些开源Spec也是提高的一种方法。
* 一定要保证Spec是SSOT（single source of truth）。如果文档之间出现了不一致，或者文档和代码之间出现不一致，一定要及时更新Spec。这样，这份Spec才能作为源代码，复制出同样功能的软件。
* 提示词中有很多“魔法词”需要学会使用：“minimal code”会让LLM生成极简的代码，“think deeply”/“ultra-think”会让LLM深度思考一个问题。不同的模型也会有不同的“魔法词”，多看多积累。
* 开发流程中可以选用多个不同模型。生成文档、分拆任务的时候使用的模型和编码模型不一定需要是同一个，不同的模型各有优势劣势，我们要选择最适合当前任务的。现在的Coding Agent都有Plan Mode和Coding Mode，说明这两种工作模式有明显区别。Cline可以对Plan和Coding模式配置不同模型，Claude Code则可以通过更改环境变量来实现模型切换。
* 相比用一个扁平的tasks.md文档定义任务列表，应该有更好的方式来组织任务。任务之间[存在相互依赖的关系](https://link.zhihu.com/?target=https%3A//www.task-master.dev/)，如果用一种结构化的方式来表示这种关系，再定义一个简单的工具来管理任务的存取，对Coding Agent来说可能更加方便。比如，如果采用多Agent同步开发各个任务，理清任务之间的依赖关系，才能确定各个Agent执行任务的顺序。

