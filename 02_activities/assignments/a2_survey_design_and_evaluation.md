# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#1`

Describe the purpose of your survey:
```
The purpose of my survey is to measure employee satisfaction and identity factors that contribut to this turnover among entry- and lower-level positions. It is intended to assess modifiable workplace factors (management support, compensation, workload, career advancement opportunity, organizational structure, flexibility/support) to help develop retention strategies. To this end, the survery assesses the current state (quantify employee satisfaction across all levels) and investigates the root cause of negative perceptions (categorize the push/pull factors contributing to high turnover rates).
```

Describe your target population, sampling frame, sampling units, and observational units:
```
My target population is a stratified sample of all current entry- and lower-level employees, as well as employees who have submitted resignation notices or terminated voluntarily within the past month. The sampling frame includes the company's HR records (current employee rosters, termination records), with personal email addresses used as contact information. 
The sampling unit is the individual employee (or former employee). I would use stratified random sampling (strata defined by employment status, employment duration, department, and job level). The main sampling strategy would be optimal allocation (randomly sampled within stratum) to capture greater variation among recent joiners, recent leavers, high-turnover departments, and currrent employees who have submitted notices.
```

Your 5-10 question survey:
```
1. What best describes your current employment status with the company?
(a) Current Employee
(b) Current Employee - resignation notice submitted
(c) Former Employee
2. How long have you been employed by the company?
(a) <1 month
(b) 1 to <3 months
(c) 3 to <6 months
(d) 6 to <12 months
(e) 1 to <2 years
(f) ≥2 years
For questions 3-7, rate your agreement from 1-5 (1 = Strongly Disagree, 5 = Strongly Agree):
3. I receive(d) adequate support, communication, and feedback from my manager.
4. I receive(d) fair compensation and benefits relative to my responsibilities and industry standards.
5. My workload and job expectations are/were clearly scoped and reasonable.
6. I perceive(d) opporunities for career growth, promotion, or development at the company.
7. The company provides the flexibility and work-life support for me to succeed.
8. Which factor has contributed the most to your decision to stay, consider leaving, or leave the company?
(a) Compensation/benefits
(b) Management
(c) Workload
(d) Career advancement opportunities
(e) Organizational structure
(f) Flexibility and work-life balance
(g) Work culture
(h) Other: ()
9. Current employees: How likely are you to look for another job in the next 6 months?
Previous employees: How important was each factor from Q8 in your decision to terminate?
10. What is one change the company should implement to maximize or improve employee satisfaction?
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type - cross-sectional sample survey (stratified by province). Sampling units were telphone numbers linked to addresses, then the individuals within the sampled households.
2. Sample size - field sample: 50,000. Invitation letters (electronic questionnaire): 40,000. Actual respondent sample: 16,149 respondents (≥15 years old)
3. Target population - residents of Canada (excluding residents of Yukon, NWT, Nunavut) (≥15 years old)
4. Sampling frame - landline and cellphone numbers from the Census
5. Survey mode(s) - electronic questionnaires, computer-assisted telephone interview (CATI). 
6. Timeline - data was collected from 2018-09-04 to 2018-12-28.
7. Response rate - 41.9% overall.
8. Weights - WGHT_PER (person-level weight, to calculate estimates of the number of persons having ≥1 characteristic), and bootstrap weights (design-based variance estimation). Weighted income distribution was also adjusted to match the previous year's Canadian Income Survey (2017) by province. 
9. Data processing - SSPE (StatCan's generalized processing system). Automatic/manual edits at macro/micro levels with checks for family, consistency, flow.
10. Cleaning, imputation, etc - Valid-range checks, built-in questionnaire flow edits, and additional edits/checks. Imputation performed: nearest-donor imputation. 
11. Sources of error - sampling error (variability estimated by bootstrap weights) and non-sampling errors (coverage error, nonresponses, response errors, processing errors)
12. Limitations, known biases, etc - Comparability to previous estimates because ths survey introduced Internet response options for the first time. Coverage limitations include exclusion of households without telephone numebrs registered within the frame.
13. Link to documentation and any additional sources used - https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234, https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&SDDS=4430, 

```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
