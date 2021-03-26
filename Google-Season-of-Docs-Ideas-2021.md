# About CloudCV

Welcome, and thank you for your interest in CloudCV/EvalAI!

CloudCV began in the summer of 2013 as a research project within the Machine Learning and Perception lab at Virginia Tech (now at Georgia Tech), with the ambitious goal of making platforms to make AI research more reproducible. We’re a young community working towards enabling developers, researchers, and fellow students to build, compare and share state-of-the-art Artificial Intelligence algorithms. We have participated in the past seven installments (2013 - 2021) of [Google Summer of Code](https://gsoc.cloudcv.org/), over the course of which our students built several excellent tools and features.

We are working on building an open-source platform, [EvalAI](https://eval.ai), for evaluating and comparing machine learning (ML) and artificial intelligence algorithms (AI) at scale. EvalAI is built to provide a scalable solution to the AI research community to fulfill the critical need of evaluating machine learning models with static ground truth data or with a human-in-the-loop. This will help researchers, students, and data scientists to create, collaborate, and participate in AI challenges organized around the globe. By simplifying and standardizing the process of benchmarking these models, EvalAI seeks to lower the barrier to entry for participating in the global scientific effort to push the frontiers of machine learning and artificial intelligence, thereby increasing the rate of measurable progress in this domain.

# About EvalAI

Progress on several important problems in Computer Vision (CV) and Artificial Intelligence (AI) has been driven by the introduction of bold new tasks coupled with the curation of large, realistic datasets. Not only do these tasks and datasets establish new problems and provide data necessary to analyze them, but more importantly they also establish reliable benchmarks where proposed solutions and hypotheses can be tested – an essential part of the scientific process. In recent years, the development of centralized evaluation platforms has lowered the barrier to compete and share results on these problems. As a result, a thriving community of researchers has grown around these tasks, thereby increasing the pace of progress and technical dissemination. EvalAI is an open-source platform that is helping to simplify and standardize the process of benchmarking AI models. We have hosted 100+ AI challenges with 10,000+ users, who have created 100,000+ submissions. Several organizations from industry such as Facebook, Google, IBM, eBay, etc., and academia such as Stanford, CMU, MIT, Georgia Tech, etc. are using it and its forked version for hosting their internal challenges instead of reinventing the wheel.

# EvalAI's Documentation

## How is EvalAI's documentation built ?

EvalAI’s documentation is built using the markdown and [Sphinx](https://www.sphinx-doc.org/en/master/). Sphinx is a tool that generates the static HTML files and they are hosted using [Read the Docs](https://readthedocs.org/). The latest documentation is available [here](https://evalai.readthedocs.io/en/latest/intro.html).

## Project Ideas

### Run a full-audit for the current documentation and add docs for challenge creation on EvalAI
The current documentation for EvalAI is outdated and inconsistent at multiple places due to the continuous development of the project. The main goal for this project is to go through the entire current documentation, check it for the inconsistencies, and create a friction log for one of the most important use cases on EvalAI, i.e. challenge creation. The challenge creation includes an end to end pipeline for creating the challenge config , uploading it on EvalAI and running the workers for evaluation. Some of the main tasks in this project will include -
* Read the current documentation to check for inconsistencies
* Create a document for missing documentation in the challenge creation process
* Add the missing documentation for challenge creation using zip file and using GitHub
* Add the documentation for running the challenge workers locally and on EvalAI
* Add FAQ section for challenge hosts to address common errors

**Mentors** - Deshraj, Rishabh

**Contact Info:**
* EvalAI Website: [eval.ai](https://eval.ai)
* EvalAI Github repository: [CloudCV/EvalAI](https://github.com/Cloud-CV/EvalAI)
* EvalAI Docs: [http://evalai.readthedocs.io/en/latest](http://evalai.readthedocs.io/en/latest)
* Gitter Channel: [gitter.im/Cloud-CV](https://gitter.im/Cloud-CV)
* Mailing list: [groups.google.com/forum/#!forum/cloudcv](https://groups.google.com/forum/#!forum/cloudcv)
* Email: [team@cloudcv.org](team@cloudcv.org)

**Required Skills**
* Good, working knowledge of English
* Familiarity with Git, GitHub, and markdown
* Familiarity with EvalAI platform


### Add docs for code upload challenge hosting and evaluation
EvalAI provides the feature for evaluating the machine learning model’s code in the containers as opposed to simply evaluating a predictions file. One of the major bottlenecks for the challenge hosts to use this feature is that there is no documentation for setting up this kind of challenge on EvalAI. With this project, we would like to add the documentation for setting up a code upload challenge evaluation on EvalAI. Some of the main tasks in this project would be -

* Update the [EvalAI-CLI](https://cli.eval.ai/) documentation with the new added features and commands.
* Add documentation and architecture diagrams for the working of evaluation of code upload challenges.
* Add [missing documentation](https://github.com/Cloud-CV/EvalAI-Starters/tree/master/code_upload_challenge_evaluation) for creating an environment docker container and agent docker container.
* Add examples for sample code upload challenge environment and agent docker container using the past hosted challenges on EvalAI.
* Work with one of the mentors to add docs for the various packages installed on the server and why are they installed.
* Add documentation for the job scheduling on the server and where are all the logs stored for each of the jobs.
* Add documentation for scaling the server resources.

**Mentors** - Deshraj, Rishabh

**Contact Info:**
* EvalAI Website: [eval.ai](https://eval.ai)
* EvalAI Github repository: [CloudCV/EvalAI](https://github.com/Cloud-CV/EvalAI)
* EvalAI Docs: [http://evalai.readthedocs.io/en/latest](http://evalai.readthedocs.io/en/latest)
* Gitter Channel: [gitter.im/Cloud-CV](https://gitter.im/Cloud-CV)
* Mailing list: [groups.google.com/forum/#!forum/cloudcv](https://groups.google.com/forum/#!forum/cloudcv)
* Email: [team@cloudcv.org](team@cloudcv.org)

**Required Skills**
* Good, working knowledge of English
* Familiarity with Git, GitHub, and markdown
* Familiarity with EvalAI platform


### Add docs for remote challenge hosting and evaluation on EvalAI
One of the features which is very frequently used on EvalAI is hosting an AI challenge such that EvalAI doesn’t have access to the private test data from challenge hosts. The aim of this project is to enrich EvalAI’s [existing documentation](https://github.com/Cloud-CV/EvalAI-Starters/tree/master/remote_challenge_evaluation) such that it won’t involve EvalAI’s admin to get into the loop of hosting such challenges. Some of the main deliverables for this project would be -

* Add documentation and architecture diagrams for the working of remote evaluation of the challenges.
* Add documentation for pulling the submissions from EvalAI’s challenge queue.
* Add documentation for updating the EvalAI when the submission is set to “RUNNING” and “FINISHED”.
* Add a FAQ section for potential errors while setting up this pipeline.

**Mentors** - Deshraj, Rishabh

**Contact Info:**
* EvalAI Website: [eval.ai](https://eval.ai)
* EvalAI Github repository: [CloudCV/EvalAI](https://github.com/Cloud-CV/EvalAI)
* EvalAI Docs: [http://evalai.readthedocs.io/en/latest](http://evalai.readthedocs.io/en/latest)
* Gitter Channel: [gitter.im/Cloud-CV](https://gitter.im/Cloud-CV)
* Mailing list: [groups.google.com/forum/#!forum/cloudcv](https://groups.google.com/forum/#!forum/cloudcv)
* Email: [team@cloudcv.org](team@cloudcv.org)

**Required Skills**
* Good, working knowledge of English
* Familiarity with Git, GitHub, and markdown
* Familiarity with EvalAI platform


# Measuring project’s success
We deploy our documentation automatically as soon as a pull request is merged to master branch. So, we will publish the documentation as the technical writers are woking and to measure success we will consider two metrics -

* Reduction in number of new challenges requiring  EvalAI-admins’ help in creation.
* Direct feedback from challenge organizers who used our documentation to create challenges.

We would consider the projects successful when -
* The number of challenges on EvalAI increases by 25% and EvalAI admins are not in the loop for onboarding those challenges.
* The number of positive feedbacks we receive from challenge hosts is greater than 90%.

# Project budget
| Budget Item                                                                                                                 | Amount | Running Total | Notes/Justification                                                 |
|-----------------------------------------------------------------------------------------------------------------------------|--------|---------------|---------------------------------------------------------------------|
| Project 1 (Technical Writer) (Run a full-audit for the current documentation and add docs for challenge creation on EvalAI) | $2500  | $2500         | Technical writer audit, update, test, and publish new documentation |
| Project 2 (Technical Writer) (Add docs for code upload challenge hosting and evaluation)                                    | $2500  | $2500         | Technical writer audit, update, test, and publish new documentation |
| Project 3 (Technical Writer) (Add docs for remote challenge hosting and evaluation on EvalAI)                               | $2500  | $2500         | Technical writer audit, update, test, and publish new documentation |
| Mentor Stipend                                                                                                              | $2700  | $10200        | 3 Mentor Stipends * 300 * 3 months =  2700                          |
| Project Swag                                                                                                                | $200   | $10400        | Stickers for EvalAI and CloudCV logo                                |
| Total                                                                                                                       |        | $10400        |                                                                     |                                                                  |   |


#  Additional information
## Previous experience with technical writers or documentation

## Previous participation in Season of Docs, Google Summer of Code or others: