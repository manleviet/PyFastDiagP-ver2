# FastDiagP Evaluation

This appendix provides the source code and scripts implementing **FastDiag** and **FastDiagP**.
Besides you can also find the dataset files and the results of the experiments, which are published in the paper.

## Repository structure

| *folder*                  | *description*                                                                                                                   |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| ./results                 | evaluation results published in the paper                                                                                       |
| ./data/linux              | stores the *Linux-2.6.33.3* feature model (CNF file), and 50 test scenarios (user requirements with different cardinalities)    |
| ./data/linux-2.6.33.3.xml | the *Linux-2.6.33.3* feature model (XML file) taken form [Diverso Lab's benchmark](https://github.com/diverso-lab/benchmarking) |
| ./solver_apps             | stores the **Sat4j** app                                                                                                        |
| requirements.txt          | lists all required Python packages                                                                                              |
| install.sh                | please execute this file before running evaluations                                                                             |
| utils.py                  | contains some utility functions                                                                                                 |
| checker.py                | contains the function checking the consistency of a given CNF formula                                                           |
| evaluate_v1.py            | evaluations for Table 3                                                                                                         |
| evaluate_v2.py            | evaluations for Table 4                                                                                                         |
| fastdiag.py               | implementation of the FastDiag algorithm                                                                                        |
| fastdiagp_v2_1.py         | implementation of the FastDiagP algorithm, in which the `maxNumGenCC = numCores - 1`.                                           |
| fastdiagp_v2_2.py         | implementation of the FastDiagP algorithm, in which the `maxNumGenCC = 7`.                                                      |
| README.md                 | this file                                                                                                                       |

## Evaluation results published in the paper

There are five files in the _./results_ folder:
1. _resultFastDiag.csv_: contains the results for the **FastDiag** algorithm.
2. Three files *resultFastDiagPV2_1_#.csv*: contains the results for the **FastDiagP** algorithm, in which the `maxNumGenCC = numCores - 1`. 
These results are summarized in Table 3. 
3. Three files *resultFastDiagPV2_2_7_#.csv*: contains the results for the **FastDiagP** algorithm, in which the `maxNumGenCC = 7`.
These results are summarized in Table 4.

> Note: `maxNumGenCC` is `maxGCC` in the paper.

## How to reproduce the experiments

The paper shows evaluation results in two Tables 3 and 4.

To reproduce Table 3's results, please use the following command:

```bash
python3 evaluate_v1.py
```

To reproduce Table 4's results, please use the following command:

```bash
python3 evaluate_v2.py
```

In the _evaluate_v1.py_, for each test scenario, the program will execute the **FastDiag** algorithm first using
_fastdiag.py_, and then the **FastDiagP** algorithm using _fastdiagp_v2_1.py_. Meanwhile, _evaluate_v2.py_ will execute 
the **FastDiagP** algorithm using _fastdiagp_v2_2.py_.

The _fastdiag.py_, _fastdiagp_v2_1.py_, and _fastdiagp_v2_2.py_ allow the following parameters:

- *in_model_filename*: A CNF file depicting the constraints representing the background knowledge for the algorithm (e.g., the constraints in a feature model)
- *in_req_filename*: A CNF file representing the product selection or user requirements for diagnosis.
- *solver_path*: The path to the solver used for the diagnosis. We only support **Sat4j** at this time
- *numCores*: The number of CPU cores to use for the diagnosis.

## Reproduce the dataset

Due to the blind review, we could not share our source code, which we use to generate inconsistent sets of requirements.
This source code will be published on GitHub when the paper is accepted to be published in AAAI'23. 
So, for the rest of this document, we describe how we generate the dataset.

The basis for these evaluations was the *Linux-2.6.33.3* feature model taken from 
[Diverso Lab's benchmark](https://github.com/diverso-lab/benchmarking).
To ensure the reproducibility of the results, we have used the seed value of **141982L** for the random number generator.

The dataset generation process consists of the following **three** steps:

#### Step 1 - Generates inconsistent user requirements

We randomly synthesized and collected 20.976 inconsistent sets of requirements, whose cardinality is between 5 and 250.
We run the **FastDiag** algorithm for each inconsistent set of requirements to identify its preferred diagnosis.
Besides, we collected information of the diagnosis process, including the runtime, the number of performed consistency checks,
and the cardinality of the diagnosis.

#### Step 2 - Classifies inconsistent user requirements

We classified the collected inconsistent sets of requirements according to the cardinality of their diagnosis.

#### Step 3 - Selects inconsistent user requirements

For groups with diagnosis cardinalities of 1, 2, 4, 8, and 16, we sorted the inconsistent sets of requirements according to 
the number of performed consistency checks and the runtime of the diagnosis. Finally, we applied the systematic sampling technique 
to select 10 inconsistent user requirements for each group. The systematic sampling technique helps to choose the most 
representative inconsistent user requirements for each group.