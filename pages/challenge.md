---
layout: single
permalink: /challenge/
kicker: "EMIP 2027 Data Correction Challenge (EMIP-DC)"
title: "Correcting drift in eye tracking data in reading source code"
# Citations (ids in _data/papers.yml), shown with the APA/BibTeX switch.
cite_use:
  - id: bednarik2020emip
    note: "If you used the EMIP dataset, please cite:"
  - id: carr2022algorithms
    note: "If you used the baseline algorithms, please cite:"
  - id: almadi2025combining
    note: "If you used Fix8, please cite:"
related:
  - carr2022algorithms
  - busjahn2015eye
  - almadi2024advancing
  - almadi2025identifying
  - kaltenberger2026sure
  - shangareev2026gazemorph
  - mercier2024dual
references:
  - bednarik2020emip
  - busjahn2015eye
  - almadi2024advancing
  - carr2022algorithms
---

<p><a class="button" href="https://github.com/nalmadi/EMIP-Challenge-2027">Challenge repository on GitHub <span aria-hidden="true">→</span></a></p>

{% include scanpath.html %}

## Introduction

Eye tracking data in general suffers from systematic error where the detected fixation position drifts from the real fixation position, resulting in an incorrect recording. In reading research in general, drift can result in moving a fixation from one line to another or from word to another, invalidating subsequent analysis of reading time and progression.

Several automated algorithms have been developed to correct drift in reading natural language, but each algorithm makes assumptions about the eye tracking data and reading behaviour. Reading source code differs substantially from reading natural language text, and one of the most relevant aspects is reading order. While natural language text from many language families is typically read linearly, from top to bottom and from left to right, reading code is characterized by non-linearity [[2]](#ref-2), [[3]](#ref-3). This means that most correction algorithms for reading natural language do not automatically work in the context of reading source code [[3]](#ref-3). Therefore, specialized algorithms are needed for correcting eye tracking data in reading source code.

## Challenge

The Eye Movement In Programming Data Correction (EMIP-DC) Challenge provides a data set of eye movement in programming, and a set of baseline algorithms to challenge researchers to come up with novel automated correction algorithms. Individual participants and teams will be invited to present their work as a peer-reviewed short paper at the Eye Movements in Programming Workshop held in Pamplona, Spain in June of 2027 (co-located with [ETRA 2027](https://etra.acm.org/2027/)).

## Tasks and datasets

The primary dataset is the EMIP dataset [[1]](#ref-1), which is a large dataset of eye movement in programming collected by 11 research labs. The original data will be provided along with a golden set of manually corrected trials by human experts as ground truth. Along with the data from the EMIP dataset, we incorporate synthetic trials with known ground truth. These synthetic trials will allow us to assess the proposed algorithms across distortion and linearity conditions.

Teams and individuals are invited to develop one or more algorithms to outperform the baseline classical algorithms provided. After the submission deadline, proposed algorithms will be tested on a hidden dataset that is not shared with participants. This is an important step to ensure the generalizability of the proposed algorithm(s).

Correction will be measured in two ways: the first is line assignment, where the goal is to restore fixations to the original line of code, and the second is word (token) assignment, where the goal is to restore fixations to the original code elements (tokens). This means that correction on both the x-axis and y-axis is acceptable. In addition, the average runtime of the proposed algorithm will be measured and factored into the overall score. We welcome all generalizable algorithms, including heuristic algorithms, traditional ML models, and modern ML/AI models and approaches.

Carr et al. [[4]](#ref-4) provide 10 baseline algorithms that will help participants see the technical expectations and provide a benchmark to improve upon.

The datasets, baseline algorithms, and Python code are in the challenge repository: [github.com/nalmadi/EMIP-Challenge-2027](https://github.com/nalmadi/EMIP-Challenge-2027).

## Data exploration

Data and baseline algorithms can be explored using the open-source tool [Fix8 (Fixate)](https://github.com/nalmadi/fix8). The tool provides means to visualize trials, generate synthetic data, introduce distortions, and examine the baseline algorithms mentioned above.

## Evaluation protocol

Each algorithm will be assessed separately, even if an individual participant or a team proposed several related algorithms. Each corrected trial will be given an accuracy score between 0 and 100, based on the percentage of corrected fixations that match the golden set. The overall score will be calculated using the following equation:

<p class="formula">Overall accuracy = 10% synthetic + 40% EMIP dataset + 50% hidden dataset</p>

This equation gives more emphasis to the accuracy on the hidden dataset, as it proves generalizability. This equation will be used for both line-assignment and word-assignment accuracy. In addition, we will benchmark the synthetic data correction across distortion and linearity conditions. Furthermore, the mean runtime of the algorithm will be calculated as follows:

<p class="formula">Overall mean time = 10% synthetic + 40% EMIP dataset + 50% hidden dataset</p>

The mean duration per trial from each data source will be aggregated to calculate the overall mean correction time.

## Manuscript

Your submission should consist of four double-column pages, including an abstract of no more than 150 words, following the [ACM style guide](https://authors.acm.org/proceedings/production-information/taps-production-workflow). The challenge manuscript should explain the unique idea behind your algorithm(s) and show the accuracy scores and figures generated. It should also include a link to a repository with a full replication package of your algorithm code, data files, and results.

## Important dates

<dl class="rows">
  <div><dt>December 21, 2026</dt><dd>Competition announced and data released</dd></div>
  <div><dt>January 1, 2027</dt><dd>Team registration opens (encouraged but not required)</dd></div>
  <div><dt>January 25, 2027</dt><dd>Online workshop and Q&amp;A on Zoom</dd></div>
  <div><dt>March 8, 2027</dt><dd>Leaderboard and release of hidden data</dd></div>
  <div><dt>March 22, 2027</dt><dd>Submission deadline</dd></div>
  <div><dt>April 7, 2027</dt><dd>Notification to authors</dd></div>
  <div><dt>April 16, 2027</dt><dd>Camera ready</dd></div>
</dl>

## Eligibility

- Individuals and teams from both academia and industry are encouraged to participate.
- Teams can consist of up to 5 members, and teams are required to disclose the contribution of each person in the team.
- One person cannot be associated with more than one submission (unless the person is in a supervisory role, i.e., last author).
- Accepted submissions are expected to present the work during the EMIP 2027 workshop, in person or virtually. Registration fees for [ETRA 2027 workshops](https://etra.acm.org/2027/workshops.html) may apply.

## Citation

{% include citations.html items=page.cite_use %}

A citation for the hidden dataset will be shared after the challenge results have been revealed.

## Relevant papers

Here are some relevant papers in the area of correcting eye tracking data in reading research:

{% include citations.html items=page.related %}

## License

All datasets included in the EMIP-DC challenge follow their respective original licenses. Code is released under the MIT License.

## References

{% include citations.html items=page.references numbered=true %}
