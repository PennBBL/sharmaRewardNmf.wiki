###**Project-specific Call from Selkie (in CFN):** 

A copy of this script is housed on CFN and can be run on the CFN server as well. It can be found at the following path: /data/joy/BBL/projects/rewardAnalysis/rewardAnalysisScripts/summaryScores/ and also has example input csvs and a test output csv.

Reward Project-specific call (includes demographics, reward scales, imaging measures, diagnosis and medications)

`Rscript /data/joy/BBL/projects/rewardAnalysisOld/rewardAnalysisScripts/summaryScores/collapse_redcap_data_across_forms_v4_test.R "Wolf Satterthwaite Repository" "1095" "/data/joy/BBL/studies/reward/summaryScores/clinical/subjectData/bblid_DOS_for_redcap_050117.csv" "/data/joy/BBL/studies/reward/summaryScores/clinical/subjectData/redcapClinical_ItemLevel_1095_050117.csv" .6 "demographics" "scanid" "studyenroll" "diagnosis" "medications" "bdi" "bdiold" "rpas" "rsas" "rpasshort" "rsasshort" "bisbas" "bdisummary" "bisbassummary" "rpasshortsummary" "rpasshortcombsummary" "rsasshortsummary" "rsasshortcombsummary" "franken" "frankenadol" "nsrs" "newfranksummary" "bbl1_restbold1_204" "ep2d_bold_mgh" "bbl1_restbold1_124" "mprage_navprotocol"` 