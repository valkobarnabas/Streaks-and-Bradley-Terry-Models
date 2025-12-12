***Anything other than the final report .pdf is not necessary to view unless one's aim is to reproduce the results!***

The quarto file in this document contains visible code that shown but not run (blocks with echo=false). This is because the original document that generated the .csv files team_abilities_2023.csv and streak_lambdas_multi_year.csv, containing the lambda coefficients for team abilities and streaks, takes >35 minutes to run. The datasets generated from the code written in the document was written to the aforementioned .csv files and read in to the final report. This means that the entire quarto file now takes less than a minute to generate the entire 31 page pdf. The simulations can be done by running the code in the quarto file, but were done in practice via a separate .R file, march_madness_simulator.R, which was used to generate 10000 simulations including and excluding streak data, all with seed 1216. Therefore if one were to run the quarto document, the simulations would be slightly different, even if the same seed was to be used. 

In summary, this zip file contains:

1) The final report .pdf file (479_project2_report.pdf)
2) The quarto document used to generate the final report pdf (479_project2_report.qmd)
3) 2 .csv files of lambdas generated from the code not run in the quarto document(team_abilities_2023.csv, streak_lambdas_multi_year.csv)
4) The .R file used to simulate the 2023 March Madness tournament using team_abilities_2023.csv and streak_lambdas_multi_year.csv (march_madness_simulator.R)
5) 3 .csv files of simulation results using n=10000 and seed 1216 (simulation_results_no_streak.csv, simulation_results_with_streaks.csv, simulation_results_comparison.csv)

Note also that to run the .qmd on another computer, you must update the file path of the .csv files being read in.


