# Aviation Accident Analysis

Overview
This project analyzes aviation accident data from 1948–2023 to help an airline insurer identify aircraft makes and models with the lowest rates of total destruction and fatal/serious passenger injuries. Only accidents from 1983 onwards are considered, assuming a 40-year maximum active lifetime for any make/model.

Data

Source: NTSB Aviation Accident dataset (AviationData_Clean.csv)
Key metrics: Aircraft destruction rate and fatal/serious injury rate per accident

Methodology
The analysis separates aircraft into two categories using a 20-passenger threshold — small aircraft (under 20 aboard) and large aircraft (20 or more). Only makes and models with sufficient accident records (≥30 for makes, ≥10 for models) are compared to ensure statistical reliability.
For each group, the following were computed and visualized:

-Mean fatal/serious injury rate and destruction rate by manufacturer
-Injury rate distributions using violin plots (small aircraft) and strip plots (large aircraft)
-Chi-squared tests to confirm statistical significance of observed differences

Two additional factors were investigated — weather conditions (VMC vs IMC) and engine type — to understand their relationship with accident severity.
Key Findings

Small aircraft: Cessna, Piper, and Beech are the top recommended manufacturers. The Cessna 172 family and Piper PA-28 variants show the strongest safety profiles with large sample sizes.
Large aircraft: Boeing and Embraer are the only manufacturers meeting the minimum sample threshold. The Boeing 737 is the only large model with enough accidents (n=52) for reliable model-level estimates.
Weather: IMC conditions produce dramatically worse outcomes — 4.7× higher destruction rate and 2.4× higher fatal/serious injury rate compared to VMC.
Engine type: Reciprocating (piston) engines show the lowest severity rates; turbojet the highest, though this partly reflects differences in aircraft size and speed.

Tools Used

pandas — data loading, cleaning, and aggregation
seaborn / matplotlib — visualizations
scipy.stats — chi-squared significance testing