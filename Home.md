
# Syndiffix: Better synthetic data quality from smarter anonymization

This article presents [Syndiffix](TODO: github release), a new approach to creating statistically-accurate and strongly anonymous synthetic data from structured data. Syndiffix is based on [Diffix](https://arxiv.org/abs/2201.04351) anonymization which was co-developed by the [Max Planck Institute for Software Systems](mpi-sws.org) and the former [Aircloak GmbH](aircloak.com), and used in commercial settings.

Compared to [CTGAN](https://arxiv.org/pdf/1907.00503.pdf) and [mostly.ai](https://mostly.ai/), the median performance of this early version of Syndiffix over a variety of datasets:

* is many times more accurate for single-column and column pair data accuracy,
* has comparable ML efficacy (better than CTGAN, worse than mostly.ai)
* and executes one to two orders of magnitude faster.

The following table shows how the median scores for Syndiffix compare to CTGAN and mostly.ai:

| How Syndiffix compares to: | CTGAN | mostly.ai |
| --- | --- | --- |
| Single-column data accuracy | 16x better | 5x better |
| Column-pair data accuracy | 70x better | 14x better |
| ML Efficacy | 70% better | 40% worse (though often better) |
| Execution time | 120x faster | 9x faster |

These improvements are possible because the anonymization principles behind Syndiffix are fundamentally more sound than with existing approaches, both parametric and non-parametric. This better anonymization leads to two important advantages:

1. For any given synthesis operation, Syndiffix is able to better push the boundaries of accuracy while remaining strongly anonymous. It is able to make fine-grained adjustments to precision and noise in different parts of the data to maximize accuracy.
2. It safely allows multiple different synthesis operations over the same data. Syndiffix remains anonymous even with multiple synthesis operations over different combinations of columns or different, overlapping ranges of the data, or for that matter repeated instances of the same synthesis operation.

We cannot overemphasize this second point. The ability to safely get multiple different views of the data, for instance focusing on individual columns or pairs of columns on one hand, or taking a view of many columns together, is key to good data analysis. Syndiffix' dramatic improvement in data quality combined with the ability to get multiple views enables an entire class of new use cases for synthetic data; those that require basic statistical functions like count, sum, average, median, standard deviation, correlation, and so on. Syndiffix' improvement in execution time opens the door to interactive data exploration applications.

Syndiffix' anonymization is strong enough that opening a Syndiffix query interface to the public is a realistic possibility. 

Syndiffix' smarter anonymization lays the foundation for substantial improvements over what is presented here. Keep in mind that this is just the first version of Syndiffix. Our current approach to producing synthetic data for ML applications is frankly simplistic. We have a long list of improvements in mind, and are confident that we can go well beyond the ML efficacy of deep learning approaches as well as improve data quality and execution time.

In the following sections, we look at the performance of Syndiffix V1, describe its underlying anonymization principles (Diffix) and how it synthesizes data, and ends with a discussion of what kinds of improvements we can expect.

## Performance of Syndiffix V1

We start by looking at the performance of Syndiffix V1, and compare it with two current popular alternatives, CTGAN and mostly.ai.

### Synthesis methods

We use the open source [SDV (Synthetic Data Vault)](https://docs.sdv.dev/sdv/) [implementation of CTGAN](https://docs.sdv.dev/sdv/single-table-data/modeling/synthesizers/ctgansynthesizer). Note that we also tested other synthesizers from SDV, including Gaussian Copula, Copula GAN, and TVAE. We found CTGAN to be consistently the best of these (with TVAE a close second), and so show only results for CTGAN.

We use the commercial product [mostly.ai](mostly.ai) partly from convenience: they offer a free service. However, mostly.ai performs substantially and consistently better than CTGAN. Mostly.ai has received a total of $33M in funding and has roughly 50 employees.

> Note that we also did initial comparisons against the [synthpop](https://synthpop.org.uk/index.html) R package for synthetic data using the non-parametric CART method. While the utility of synthpop is extremely good, it has not really been designed for strong anonymity by [GDPR criteria](https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf). We found cases of high-confidence singling-out and inference. Since we are interested only in methods with strong anonymization, we chose not to include synthpop in our analysis.

### Datasets

We compare the three techniques over 58 separate datasets:

* 15 are synthesized 2-column datasets, 13 with 10K rows and 3 with 20K rows. They have a variety of continuous and categorical columns with varying marginal distributions and levels of dependence. ([Download here](https://mpi-sws.org/~francis/sampleDatasets/2columnDatasets.tar.gz))
* 24 are synthesized 8-column datasets with 10K rows, also with a variety of types, distributions, and dependence. ([Download here](https://mpi-sws.org/~francis/sampleDatasets/8columnDatasets.tar.gz))
* 19 are based on real data taken from a variety of sources:

| Dataset | Rows | Columns | Source |
| --- | --- | --- | --- |
| adult | 32561 | 15 | [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| age-weight-sex | 3205 | 3 | [Kaggle Male and Female height and weight](https://www.kaggle.com/datasets/saranpannasuriyaporn/male-female-height-and-weight) |
| alarm | 20000 | 37 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| asia | 20000 | 8 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| BankChurners | 10127 | 22 | [Kaggle Bank Churners](https://www.kaggle.com/code/gilrolnik/bank-churners) |
| census | 299285 | 41 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| census_extended | 65122 | 19 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| child | 20000 | 20 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| credit | 284807 | 30 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| expedia_hotel_logs | 1000 | 25 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| fake_hotel_guests | 1000 | 9 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| insurance | 20000 | 27 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| intrusion | 494021 | 41 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| KRK_v1 | 1000 | 9 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| moers_bussgelder | 581429 | 12 | City of Moers, Germany (with synthesized plate numbers) |
| news | 39644 | 59 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| student_placements | 215 | 17 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| student_placements_pii | 430 | 18 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| taxi-one-day | 440257 | 22 | NYC Taxi City Data |

Each of the above datasets can be downloaded from mpi-sws.org/~francis/sampleDatasets/<dataset_name>.tar.gz.

> Note that three datasets from SDV were not used, covtype, mnist12 and mnist28. Each of these datasets contain one-hot-encoded columns rather than the original pre-one-hot-encoded data. ML efficacy on these tables was poor, and since in any event it would make more sense to synthesize the pre-one-hot-encoded tables, we excluded these.

### 2-column tables

![image](https://github.com/diffix/internal-strategy/assets/2162345/47a90a10-e831-4005-8d25-4fbb11f34c7d)


