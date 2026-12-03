[Call page](https://apply-for-innovation-funding.service.gov.uk/competition/2623/overview/56eca707-9b29-493a-b192-a2b19bcdf7ce)

* have total eligible grant funding request between £100,000 and £500,000 for Phase 1 feasibility studies with potential progression to Phase 2 prototyping up to £3 million
* last between 6 and 9 months
* start by 1 June 2027
* end by 29 February 2028

#### Title

Whippet: Slashing Joules per Token at the Edge

#### Summary (not scored)

> Describe your project briefly and be clear about what makes it innovative. We use this section to assign the right experts to assess your application.
> Your answer can be up to 400 words long.





#### Public description (not scored)
> Describe your project in detail and in a way that you are happy to see published. Do not include any commercially sensitive information.
> If we award your project funding, we will publish this description. This can happen before you start your project.
> Your answer can be up to 400 words long.



#### Scope (not scored)
> Your answer must sufficiently explain:
> * how will your project help advance UK AI hardware capabilities and support the development of globally competitive AI hardware technologies
> * how could the technology progress into downstream demonstration, deployment or commercialisation opportunities
> * what market need or challenge does your technology address
> * who are your target customers and end users
> * what novel AI hardware technology, component, architecture or system will you develop
> If your project is not in scope, it will not be sent for assessment. We will tell you the reason why.
> Your answer can be up to 400 words long.

<!-- Draft 4 for the Whippet story, in plain language with bullets. 393 words of 400 with the bullet markers counted, 385 without. Theme 1, priority edge inference. It credits Cambridge and Imperial for PLENA, names what the open release covers and states that Quettaflop AI develops the software kernels. Sources for every fact are in research_notes.md, sections 13, 14 and 19. -->

This project addresses Theme 1, Compute, under the priority edge inference. Whippet is a chip design that reduces the energy robots and other embedded devices use to run language models and AI agents.

Novel technology. Whippet is an accelerator, a processor specialised for language models, that a chip maker builds into its own chip. It builds on PLENA, our joint work with the University of Cambridge and Imperial College London, accepted at ISCA 2026, and combines three hardware techniques.

- A flattened systolic array, a long and narrow arithmetic unit, matches the calculations of long tasks.
- The model and the record of the task are stored with as few as 4 bits for each number.
- Attention is computed in one pass with intermediate data kept on the chip, a method called FlashAttention.

An automated design tool adapts the accelerator to each customer's model and power budget.

Market need. The PLENA study shows that AI agents consume about 100 times more tokens for each request than chat. Devices must run them within small memory and power budgets. The UK AI Hardware Plan expects "application-specific chips, particularly those tailored towards inference, edge and embodied AI, AI agents and specific AI models".

Customers and end users. Our customers are device makers with chip teams and semiconductor companies that supply robots and embedded devices. End users operate these devices.

UK capability. The project advances chip design, which the UK AI Hardware Plan names as a UK strength.

- The University will release the chip description and the design tools under the open source Apache 2.0 licence, so any UK team can build on them.
- Quettaflop AI, a UK company, will develop the software kernels that run AI models on the chip, and sell the complete AI system worldwide.

Downstream route. In simulations of data centre systems, PLENA reached up to 4.04 times the energy efficiency of an NVIDIA A100.

- Phase 1 selects a robot reference design by simulation with energy as a goal, runs a reduced version on a reprogrammable FPGA chip, and completes a chip layout with power results.
- Phase 2 will manufacture a test chip and deliver proven designs to first customers before 2030.
- The call lists edge and embodied projects as likely candidates for the Scaling Inference Lab. Quettaflop AI is the technology partner for its first cluster.

#### Applicant location (not scored)
> You must state the name and full registered address of your organisation and any non-funded partners or UK subcontractors working on your project.
>  We are collecting this information to understand more about the geographical location of all applicants.


#### Which of these options, if any, best represents the nature of your innovation? (not scored)
> * new product, technology or service
> * improved product, service, or solution
> * other, please specify
> * don’t know
> Your answer can be up to 400 words long.




#### Trusted Research and Innovation (not scored)

> You must explain if your proposed project work relates to [UKRI’s Trusted Research and Innovation (TR&I) Principles](https://www.ukri.org/publications/ukri-trusted-research-and-innovation-guidance/), including:
> * a list of any dual use (both military and non-military) applications to your research
> * a list of the areas where your project is relevant to one or more of the [17 areas](https://www.gov.uk/government/publications/national-security-and-investment-act-guidance-on-notifiable-acquisitions/national-security-and-investment-act-guidance-on-notifiable-acquisitions) of the UK National Security and Investment (NSI) Act
> * whether an export control license is required for this project under the [academic export control guidance](https://www.gov.uk/guidance/export-controls-applying-to-academic-research#when-uk-strategic-export-controls-apply) and the status of any applications
> * a list of any items or substances on the UK Strategic Export Control List
> If your proposed work does not relate to UKRI’s TR&I Principles, your answer must confirm this. We may ask you to provide additional TR&I information at a later date, in line with UKRI TR&I Principles and funding terms and conditions.
> Your answer can be up to 400 words long.





#### Explain how the research organisation will translate the innovation into commercial impact (not scored)

> This question only applies to research organisations. If you are not a research organisation, state "Not applicable".
> Describe the key steps required before commercial deployment, the anticipated timeline for market entry, and any barriers to commercialisation and how these will be addressed.
> Your answer can be up to 400 words long.





#### Intellectual property detail (not scored)
> Describe your formal Intellectual Property (IP) strategy and the progress you have made?
> You can read more in the UK Government guide to [understanding intellectual property](https://www.gov.uk/intellectual-property-an-overview).
> Your answer can be up to 400 words long.


------------


#### 12. What is the problem that your innovation will address?
> Describe the problem clearly. Focus on the issue itself, not your solution.
> * In your answer you must describe:
> * how widespread the issue is
> what the consequences are if it remains unaddressed
> You must detail any research or evidence that supports your response.
> Your responses to this question must focus on the problem it addresses not the detail of your innovation.
> Your answer can be up to 400 words long.

<!-- Draft 1 for the Whippet story, in plain language with bullets. 391 words of 400 with the bullet markers counted, 380 without. It replaces the LARK draft, which stays in the git history. Every figure and quotation was checked against its saved source. Sources are in research_notes.md, section 14. -->

The chips in robots and other devices use too much energy for each token, the unit of text that a language model reads or writes. They therefore cannot run capable language models and AI agents within their battery and memory limits.

The problem is widespread.

- The International Energy Agency reported in 2026 that AI in robots, vehicles and edge devices "will shift electricity demand beyond data centres".
- It found that AI agents, which work in many steps, "can consume orders of magnitude more tokens per interaction than a simple query".
- The benchmark body MLCommons added a test for AI agents on devices in 2026 because they "are increasingly hosted on edge computing devices".
- NVIDIA reports over 7,000 customers for one family of edge modules.
- The UK Smart Machines Strategy 2035 asks for small language models on devices "with low power silicon".

The problem has three causes.

- Memory speed. To write each token, a chip must read the model and its record of the task from memory. Memory therefore sets the speed, not computing power. Google and Purdue University researchers tested a robot AI model on two NVIDIA modules. The newer module has five times the computing power, yet it was only 1.4 times faster and remained 200 to 300 times too slow for real-time control.
- Memory size. The record of the task grows with every step. University of Leeds researchers report that it reaches 9 GB for a 4 billion parameter model that serves four requests of 16,000 tokens, more than the 7.5 GB of the model itself.
- Battery power. The International Energy Agency reports that some multi-purpose robots operate for only one to two hours on a charge. UC Berkeley and Microsoft researchers found that larger onboard processors "drain robot batteries considerably faster, by up to 160%".

Three consequences follow if the problem remains.

- Robots stay limited to short tasks and small models, or depend on a network connection.
- AI on devices wastes energy. A 2026 study measured phones as about 3 times less energy-efficient for each token than a data centre server that batches requests.
- Device makers depend on one supplier. The robot maker 1X calls one NVIDIA module "the only product on the market" for its needs. UK companies Humanoid and Wayve use the same processor family.

#### 13. Provide a detailed description of your idea.
> You must refer to the problem you have identified in the question 12 Problem above, and how this idea intends to address it.
> Do not consider market sizing, project management or risks in your answer.
> Your answer can be up to 400 words long.

<!-- Draft 2 for the Whippet story, in plain language with bullets. 393 words of 400 with the bullet markers counted, 387 without. It replaces the LARK draft, which stays in the git history. Every PLENA figure was checked against the paper or the project page. Sources are in research_notes.md, sections 13, 14 and 19. -->

Whippet is a chip design for running language models and AI agents on robots and embedded devices. Its goal is the lowest energy for each token within the memory and battery limits of the device.

Whippet builds on PLENA, the chip architecture that we developed with the University of Cambridge and Imperial College London, accepted at ISCA 2026. It is built around memory, not computing power, and addresses each cause from Question 12.

- Memory speed. Whippet moves less data for each token. It computes attention, the core operation of a language model, in one pass and keeps intermediate results on the chip, a method called FlashAttention. Its arithmetic unit is long and narrow, which matches the calculations of a device that serves one user. Conventional square units stay underused. In our study the narrow shape reduced the energy of the main calculations by up to 52%.
- Memory size. Whippet stores the model and the record of the task with 4 bits for each number instead of 16. A transformation step in the hardware limits the loss of accuracy. In our study this reduced memory use and the peak rate of data movement to one quarter. Average accuracy on six tests fell by less than 4 percentage points.
- Battery power. An automated design tool chooses the best version of the chip for each AI model. Today it balances accuracy, speed and chip size. The project adds energy as a goal, and the memory and power limits of the device as constraints.

PLENA includes the hardware design, the software that prepares AI models for the chip, and a simulator. In simulations of data centre systems it reached up to 4.04 times the energy efficiency of an NVIDIA A100 graphics processor. These results do not yet cover edge devices. The project makes three advances.

- It adds energy to the simulator and checks it against detailed circuit results.
- It models the memory used in edge devices instead of data centre memory.
- It selects a reference design for a robot task by simulation, runs a reduced version on a reprogrammable FPGA chip, and completes a chip layout with power results.

We will report joules per token against an NVIDIA robot module on the same AI model and task. This contributes to the Theme 1 outcome of reduced energy consumption for AI inference.

#### 14. Benefits
> Outline the benefits you expect to result from your innovation in more detail.
> In your explanation, include specific metrics or indicators that you intend to use to measure these benefits.
> Your answer can be up to 400 words long.

<!-- Draft 2 for the Whippet story, in plain language with bullets. 393 words of 400 with the bullet markers counted, 383 without. The target of feedback from three companies is a proposal that the applicant has not yet confirmed. Sources are in research_notes.md, sections 17 and 19. -->

Whippet's main benefit is less energy for each token on robots and embedded devices. This gives longer battery time, more capable AI and lower electricity use.

Phase 1 measures four indicators.

- Energy. Joules per token and joules for each completed task. The baseline is an NVIDIA robot module, measured on the same AI model and task. NVIDIA states 44.6 tokens per second for an 8 billion parameter model on its largest module, rated at up to 130 W. That is at most about 3 joules for each token. Our target is half the measured baseline or less.
- Memory. Gigabytes for the model and the record of the task. The PLENA study reached one quarter of 16-bit storage.
- Accuracy. At least 97% of the reference score, the rule of the MLCommons test for AI agents on devices.
- Chip size, which affects cost and the carbon footprint of manufacture.

Four groups benefit.

- Device makers and chip companies receive a complete AI system fitted to their model and power budget, and an alternative to a single supplier. The University designs the chip and Quettaflop AI develops its software kernels. Our Phase 1 target is feedback from three such companies on the design.
- Robot operators gain working time. One research robot has a 216 Wh battery and uses 30 W for sensors and motors. A 130 W AI computer at full power limits it to about 1.4 hours. Half the energy for each token gives about 2.3 hours.
- Users keep sensitive data on the device.
- UK chip designers can build on the open release. Two researchers gain chip design experience in Edinburgh, which will host the UK Advanced Chip Design Academy. Scotland's 2026 AI Strategy proposes "leading in low-energy, semiconductor-enabled data centre and edge-AI technologies".

This supports the Theme 1 outcomes of reduced energy consumption for AI inference and new UK export opportunities.

Two negative effects are possible.

- Storage with 4 bits can reduce accuracy. The accuracy rule is a fixed limit in the design tool, and the record of the task can use 8 bits.
- Manufacture has a carbon cost. A 2026 study attributes 84 to 87% of the environmental impact of AI on phones to it. Whippet is therefore built into a chip that the device already needs, and chip size is a design goal.

#### 15. What are the key milestones you are aiming to achieve through this award?
> You must focus specifically on what the funding from this competition will enable you to do.
> Your milestones must fit within your anticipated timeline for project delivery.
> You don’t need to provide the full project plan in the answer to this question.
> Your answer can be up to 400 words long.

<!-- Draft 2 for the Whippet story, in plain language with bullets. 388 words of 400 with the bullet markers counted, 379 without. The months in which Quettaflop AI delivers the software kernels are a proposal. Sources are in research_notes.md, sections 17 and 19. -->

Phase 1 runs for nine months from June 2027. It answers one question. Can Whippet halve the energy for each token of today's robot computers, within the memory and power limits of a device? Six milestones lead to the answer.

- Month 2. Baseline. We measure joules per token and tokens per second on an NVIDIA robot module with a certified power analyser. We use two tasks, the MLCommons test for AI agents on devices and one open robot AI model. We fix the memory and power limits of the target device. The output is a public baseline report.
- Month 3. Accuracy decision. We test 4-bit storage on both tasks in software. The pass mark is the rule of the MLCommons test, at least 97% of the reference score. If the 4-bit record of the task fails, the design continues with 8 bits for the record.
- Month 4. Energy in the simulator. The simulator reports energy and models the memory used in devices. Success means power figures within 10% of detailed circuit results.
- Month 6. Reference design. The design tool selects one design for the target device by simulation. Quettaflop AI delivers the software kernels, the low-level programs that run AI models on it. Success means a predicted halving of joules per token against the baseline, within the accuracy rule.
- Month 8. Working prototype. A reduced version of the design runs a language model of at least 1 billion parameters with these kernels on a reprogrammable FPGA chip. Success means outputs identical to the simulator and measured speed within 10% of its prediction.
- Month 9. Chip layout. We complete the layout of the reference design for a manufacturing process that a chip manufacturer offers today. The outputs are power, speed and chip size after layout, the final joules per token for the accelerator and its memory, and the open release under the Apache 2.0 licence.

The milestones prepare the next stage.

- The Month 9 result decides Phase 2. We proceed to a test chip if the layout confirms the halving.
- We deliver a costed plan for the test chip on a shared manufacturing run.
- The chip design and the software kernels form a complete AI system. The published results give customers and investors evidence of its energy, speed and size.

#### 16. What steps will you be taking to ensure successful delivery of your milestones?
> Your response must consider how you will achieve these key milestones.
> Your answer can be up to 400 words long.

<!-- Draft 1 for the Whippet story, in plain language with bullets. 389 words of 400 with the bullet markers counted, 375 without. The split of tasks between the two researchers, the nightly tests, the meetings and the inputs are proposals for the applicant to confirm. Sources and the points to confirm are in research_notes.md, section 19. -->

We deliver the milestones in three steps. Each step gives stronger evidence for the energy claim.

- Measurement and simulation, months 1 to 6. We measure the NVIDIA baseline, test accuracy in software and add energy to the simulator. The design tool then selects the reference design. The prototype and the layout start after this selection.
- Prototype, months 6 to 8. A reduced version runs on an FPGA board that is available immediately. It shows that the simulator predicts function and speed correctly.
- Chip layout, months 6 to 9. The layout gives power, speed and chip size for a real manufacturing process. It is the strongest evidence before a chip is made.

We keep the comparison fair. We run an AI model for which NVIDIA publishes results, with NVIDIA's own software, and first reproduce the published speed. We report the power of the whole module and of its graphics processor separately.

Each task has an owner.

- The project lead owns the plan and the decisions in months 3, 6 and 9.
- One researcher leads the chip description, the prototype and the layout. The other leads the simulator, the design tool and the accuracy tests.
- Quettaflop AI develops the software kernels, the low-level programs that run AI models on the chip.

We monitor progress in three ways.

- Each milestone has a pass mark and a written report. A missed pass mark triggers the fallback in the risk register.
- Automated tests run every night. They compare the chip description, the simulator and the kernels on the same inputs.
- The team meets every week. A monthly review with Quettaflop AI checks progress and updates the risk register.

The baseline report and the final results are public, so others can repeat the measurements.

The inputs are matched to the milestones.

- Before the start. We apply for the chip design software and the process kit, because approval can take up to three months.
- Month 1. We buy the NVIDIA module, a certified power analyser and an FPGA board that is in stock.
- Months 1 to 3. The AI models are open and the MLCommons test is public.
- From month 1. The PLENA chip description, compiler and simulator are the starting point.
- Throughout. Accuracy tests and simulations run on University computing servers.

#### 17. What skills, capabilities or experience does your team have that will help you deliver your innovation?
> You must include any skills, knowledge, or experiences that are applicable.
> Your answer can be up to 400 words long.


#### 18. Customers detail
> What are the key characteristics or needs of your target customers?
> Your answer can be up to 400 words long.


#### 19. How does your business or innovation set itself apart from the competitors you have identified?
> Provide specific examples and evidence where possible.
> Your answer can be up to 400 words long.

<!-- Draft 2 for the Whippet story, in plain language with bullets. 393 words of 400 with the bullet markers counted, 383 without. It makes no claim to be first. Sources are in research_notes.md, sections 15, 18 and 19. -->

Whippet meets four kinds of competition.

- NVIDIA robot modules lead the market. Their software is complete, and they already store the model at 4 bits and the record of the task at 8 bits. Their weakness is power and price. The largest module is rated at up to 130 W and lists at 4,999 US dollars in volume.
- Low-power AI chips use a few watts but serve small models. Hailo states over 10 tokens per second on models of 2 billion parameters at 2.5 W.
- Suppliers of accelerator designs share our business model. Expedera, Ceva, Synopsys and RaiderChip license proprietary designs that a customer builds into its own chip. Ceva signed 10 licences in one quarter of 2026.
- A data centre is the main alternative. Servers are efficient because they batch requests, but the device needs a network and private data leaves it.

Research groups have published hardware for low-precision records and one-pass attention, and software can already store the record at 4 bits. We therefore claim the combination in one open design.

Whippet differs in three ways.

- It stores the model, the working values and the record of the task at 4 bits and computes attention in one pass. We found no commercial edge product that states a record below 8 bits or one-pass attention in hardware.
- It is open under the Apache 2.0 licence. Customers can inspect, simulate and change the design before they pay.
- An automated tool fits the design to the customer's model and power budget.

The evidence so far comes from simulations of data centre systems. PLENA reached up to 4.04 times the energy efficiency of an NVIDIA A100 and almost twice the useful computing per unit of chip area of the best earlier design. Phase 1 adds edge evidence on the MLCommons test, where NVIDIA has a published result.

NVIDIA can lower the precision of its record in software. Our advantage can last for three reasons.

- The hardware is built for 4-bit storage and one-pass attention. Phase 1 tests whether a general processor can match its energy.
- Each customised chip needs new low-level software, called kernels. Quettaflop AI develops them, and our joint KernelCraft study shows that AI agents can write correct kernels for new chips.
- The test chip in Phase 2 gives customers proof on silicon.

#### 20. Route to market
> Outline the key steps and timeline for bringing your innovation to market. In your response, include detailed information on the following areas where relevant:
> * product development milestones: describe the critical phases and checkpoints in your product development process
> * supply chain and manufacturing: explain your strategy for sourcing materials and manufacturing your product, including any partnerships or logistical considerations
> * sales channels and partnerships: identify your planned sales channels and any strategic partnerships that will facilitate market entry
> Your answer can be up to 400 words long.


#### 21. Risk detail
> You must outline the top three risks in more detail. For each identified risk, explain what actions you will take to mitigate its impact.
> You must submit a risk register as an appendix to support your answer. It must be a PDF no larger than 10MB. It can be up to two A4 pages and must be legible at 100% zoom.
> Or the plain text box can be up to 400 words long.


answer it in risk_analysis.tex

<!-- Draft 1 of the risk register is in risk_analysis.tex. It compiles to two A4 pages with 14 risks and a table of key inputs. Its part "The three main risks" has 393 words with the bullet markers counted, so it also fits the text box. Lines that start with "% CHECK" in that file mark statements that the applicant has not yet confirmed. Sources are in research_notes.md, section 19. -->






