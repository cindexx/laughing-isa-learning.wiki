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
