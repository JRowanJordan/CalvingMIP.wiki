CalvingMIP experiments are currently split into several broad categories, namely **Model Capability**, **Calving Algorithm**, and **Calving Law**.

**Model Capability** experiments are any tests performed by individual participants to demonstrate their confidence in their model’s capability to simulate ice shelf calving. Due to the expected wide range in model configurations and approaches to ice shelf calving we do not explicitly prescribe what form these tests should take. Whilst we do not require participants to perform these tests, we strongly recommend that participants do so as a useful exercise. Example tests could be demonstrating that an ice shelf can be retreated at a given rate independent of grid resolution, can advance the front boundary, fully retreat towards grounded ice, etc. We strongly encourage participants to show the results of any Model Capability tests on their individual participating model section (such as has beend done for [f,ETISh](https://github.com/JRowanJordan/CalvingMIP/wiki/f.ETISh)).

**Calving Algorithm** experiments are designed to test and compare participating model ability to simulate ice shelf calving with directly imposed rates of calving front migration. By directly comparing results to a "known" solution we hope to gain a better understanding of model capabilities to impose a calving rate without concerning ourselves with the particular physical basis (Calving Law) for generating that calving rate. More details of individual experiemts and example results using the f.ETISh model are found in following sections.

- [Calving Algorithim 1](https://github.com/JRowanJordan/CalvingMIP/wiki/Calving-Algorithim-1) - A test of models ability to maintain a steady state calving front.

- [Calving Algorithim 2](https://github.com/JRowanJordan/CalvingMIP/wiki/Calving-Algorithim-2) - A test of models ability to impose a fixed rate of calving front retreat.

- [Calving Algorithim 3](https://github.com/JRowanJordan/CalvingMIP/wiki/Calving-Algorithim-3) - A test of models ability to impose a fixed rate of calving front advance.

- [Calving Algorithim 4](https://github.com/JRowanJordan/CalvingMIP/wiki/Calving-Algorithim-4) - A test of models ability to generate a steady state in response to an imposed, non uniform calving rate.

**Calving Law** experiments are designed to test how different Calving Laws respond to changes in external forcing. Participants will be asked to tune their models to a common, initial steady state. An external forcing will then be applied, and the varying responses of different calving laws compared and contrasted.

Required model output and formatting is discussed [here.](https://github.com/JRowanJordan/CalvingMIP/wiki/Experimental-results-and-data-formatting)