# Heliocast: a day-ahead solar forecast for Antwerp

Group project for Introduction to Machine Learning, MSc in Financial Engineering, EDHEC (2026-2027).
Team: Charles Perret, Hemangini Jena, Kshitij Kochar, Piyush Bhatti, Sharmistha Mookerjee.

Every day at noon, tomorrow's electricity is sold at auction. Whoever sells solar power has to commit, before then, to a volume for each part of the next day, without knowing what the clouds will do. Promise too much and the missing power has to be bought later, usually at a worse price. Promise too little and the extra power is sold late, usually at a worse price as well. Either way, the error costs money.

Heliocast is a forecast built for that moment. At 11:00, one hour before the auction closes, it estimates how much the solar panels of the province of Antwerp will produce in each hour of the next day, using only what a trader can know at that time.

**Where to start**

| If you want | Read |
|---|---|
| The business case: the client, how power is sold, what a better forecast is worth | `PROJECT_CONTEXT.md` |
| What was built and how well it works | [The short version](#the-short-version), just below |
| Why it was built this way | [Why we built it this way](#why-we-built-it-this-way) |
| To run the code | [How to run it](#how-to-run-it) |
| The full account, with figures and tests | `report/report.pdf` |

## The short version

**What it forecasts.** The load factor: solar output divided by installed capacity, a number between 0 and 1. A forecast of 0.40 for 13:00 means 40 MW for every 100 MW of panels. There is one value per hour of the next day.

**How it was built.**

1. We collected two and a half years of measured solar output from the grid operator Elia, together with the weather forecasts that were available the day before each of those days.
2. We added what physics gives for free: where the sun is at each hour, and how much sunlight a cloudless sky would deliver.
3. We trained two models on the first 19 months. One is a simple straight-line model (an elastic net), kept as a reference. The other is a random forest, which is the product.
4. We scored both, once, on the last 12 months, which neither model had seen, against two benchmarks: a naive rule that copies the last full day, and Elia's own day-ahead forecast.

**How well it works.** The score is the average size of the error (MAE), in points of installed capacity, on daylight hours. One point on a 100 MW portfolio is 1 MW sold wrongly in that hour. The last column adds those errors up over the test year.

| Forecast | Validation MAE | Test MAE | Test MAE, 95% interval | Energy mis-sold per year, per 100 MW |
|---|---|---|---|---|
| Naive rule (persistence) | 7.51 | 8.01 | 7.09 to 8.99 | 37,550 MWh |
| Elastic net (linear reference) | 5.46 | 4.54 | 4.11 to 4.96 | 21,267 MWh |
| **Random forest (the product)** | **4.52** | **4.01** | **3.63 to 4.38** | **18,794 MWh** |
| Elia day-ahead forecast | 3.57 | 3.08 | 2.77 to 3.40 | 14,445 MWh |

Validation is four time-ordered blocks covering 26 October 2024 to 25 October 2025. Test is 26 October 2025 to 25 October 2026.

**What the results show.**

- Heliocast halves the error of the naive rule (4.01 against 8.01), and so halves the energy sold wrongly.
- It is better than a simple linear model built on the same inputs (4.01 against 4.54), so the more flexible model earns its place.
- Both differences are statistically significant: they are too large to be luck in the test year (test on daily errors with Newey-West standard errors, p < 0.0001).
- The test year was set aside before any modelling, and the model was not adjusted after it was scored.

**What they do not show.**

- Heliocast does not beat Elia. Elia's forecast is about one point more accurate (3.08 against 4.01), in every quarter of the year, and that gap is significant too. Elia is the grid operator and has data we do not have.
- Other provinces, or more than one test year, have not been tested.
- The MWh figures are volumes, not euros. We did not put a price on the errors.
- The forecast is one number per hour. It gives no range around that number and no 15-minute detail.

**Five words used everywhere.**

| Word | Meaning |
|---|---|
| Load factor | Output divided by installed capacity, between 0 and 1. It is what we forecast |
| MAE | Mean absolute error: the average size of the forecast error, ignoring its sign. Lower is better |
| Validation | Scoring the models on recent months of the training period, to choose their settings without touching the test year |
| Test year | The last 12 months, used once, at the end, to measure accuracy |
| Benchmark | A forecast we compare ours against: the naive rule and Elia's forecast |

## Why we built it this way

Most of the work in a forecasting project is not the model. It is making sure the test is fair: that the model is judged on days it has never seen, with only the information a trader would have had. Most of the choices below follow from that one concern. The report gives the detail.

### The data

**Why forecast the load factor and not megawatts?** Installed capacity in Antwerp keeps growing. In megawatts, the model would mix two things: the weather, and the growth of the fleet. Dividing output by capacity removes the second, so the model only has to learn the weather.

**Why use the weather as it was forecast, not as it turned out?** Because a trader at 11:00 only has the forecast. An archive closer to the real weather exists, and using it would have made our scores look better than they would be in real use. This choice had a price: day-ahead forecasts are only archived from March 2024, so our history is short.

**Why score daylight hours only?** At night output is zero and every forecast is right. Counting those hours would shrink all the errors and hide the differences between forecasts.

**Why does the naive rule look two days back, not one?** At 11:00 today, this afternoon has not happened yet. The last full day a trader has seen is yesterday, which is two days before delivery.

**Why hourly, and why Antwerp only?** The weather forecast is hourly, so Elia's quarter-hour readings are averaged into hours (megawatts measure power, so the four readings are averaged, not summed). The results are for Antwerp only. Another province needs its day-ahead weather downloaded and the pipeline rerun.

### How the data was divided

**Why split by date?** Weather on neighbouring days is similar. A random split would put days from the same week on both sides, and the model would be tested on days it had almost seen. Splitting by date reproduces real use: learn from the past, forecast the future. The first 19 months train the models and the last 12 test them.

**Why a test period of exactly one year?** Solar output depends on the season. A full year tests every season once, so the score is not flattered by a sunny stretch or penalised by a dull one.

**Why was the test year opened only once?** A model that is adjusted after looking at its test score has, in effect, been trained on the test data. Its score would no longer tell us how it does on new days. So the test year was set aside in the first lines of the code and scored at the very end.

**Then how were the settings chosen?** On four blocks of three months inside the training period. Each block is forecast by a model that has seen earlier months only, and together they cover a full year, so every season is checked. Ordinary cross-validation mixes past and future and would have been too optimistic.

### The inputs

**Why compute the sun's position ourselves?** It follows exactly from the place, the date and the hour. Giving it to the model, along with the sunlight a clear sky would deliver, means the model does not have to learn astronomy from 19 months of data. A clear-sky index (forecast sunlight divided by clear-sky sunlight) then isolates the effect of cloud.

**Why is Elia's forecast not an input?** It is the benchmark we compare with. Feeding it in would turn the product into a correction of Elia's forecast, which is a different product. The report lists that as something to try with more time.

**Why leave out installed capacity and the day of the year?** Capacity rises steadily, so it would act as a clock. The capacities of the test year were never seen in training, and a forest cannot extrapolate beyond the values it has seen. The day of the year adds nothing once the sun's position is known (validation error 4.53 with it, 4.52 without), and with each season seen only once or twice in training, the forest could use it to memorise the weather of particular weeks.

### The models

**Why a random forest?** Solar output works like a multiplication: possible sunlight times the share that gets through the clouds. A forest learns such combinations without being told. It is also hard to overfit and has few settings, which suits a short history.

**Why train a linear model beside it?** To answer one question: was a more complex model needed? The elastic net is a penalised linear regression (ridge and lasso combined), the simplest serious model on the same inputs. On the test year it scores 4.54 against 4.01 for the forest, a significant gap, so the answer is yes. It was added after the forest's first test score, as a comparison only, and tuned on the validation blocks.

**How were the forest's settings chosen?** We tried 20 combinations. The best and the worst differ by 0.16 points, so the forest is not sensitive to its settings. The combination used (one third of the inputs offered at each split, at least 20 hours per leaf, 300 trees) was fixed on 25 November 2026, before the test year was scored.

**Why is the forest not updated during the test year?** Training it once and freezing it is the cautious case. Retraining every month lowers the error from 4.01 to 3.89. We report that separately and do not use it for the headline number.

### How results are measured

**Why the mean absolute error?** A trader pays for every megawatt of error, whether the forecast was too high or too low. MAE measures exactly that average size. RMSE (which weighs large errors more) and bias (whether the forecast is too high on average) are reported beside it.

**How do we know the differences are not luck?** Hourly errors are not independent: a cloudy afternoon makes several hours wrong together. So errors are added up per day, and the daily differences between forecasts are tested with Newey-West standard errors, which allow for links between neighbouring days. A block bootstrap, a second and independent method, gives the same intervals.

## How to run it

### Setup

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Order of execution

| Step | Command or file | What it does | Output |
|---|---|---|---|
| 1 | `python download_elia.py` | Downloads the Elia solar data (about 150 MB) | `ods032.parquet` |
| 2 | `python download_weather_dayahead.py` | Downloads day-ahead weather forecasts (see the note below the table). Antwerp by default. Optional: the file is already in the repository | `weather_belgium_dayahead.parquet` |
| | `python download_weather.py` | Downloads the older weather file for the 11 areas. Only needed for the comparison in `exploration/explore_weather_dayahead.ipynb`. Optional: the file is already in the repository | `weather_belgium.parquet` |
| 3 | `exploration/explore_elia.ipynb` | Quality checks and first look at the Elia data for Antwerp, and the accuracy of Elia's own forecasts | in the notebook |
| 4 | `exploration/explore_weather_dayahead.ipynb` | Visual exploration and quality checks of the day-ahead weather file for Antwerp, and a comparison with the older weather file | in the notebook |
| | `exploration/explore_weather.ipynb` | The same exploration for the older weather file, kept for reference | in the notebook |
| 5 | `01_prepare_data.ipynb` | Cleans Elia and the day-ahead weather, joins them, builds the target, flags daylight and the train/test split. Keeps every area in the weather file | `model_table.parquet` |
| | `exploration/explore_model_table.ipynb` | Explores the table built in step 5: the target, how the weather forecast relates to output, the benchmark scores on the training period, and training against test. Optional | in the notebook |
| 6 | `02_features.ipynb` | Adds the engineered inputs for the working area: sun position, clear-sky irradiance, clear-sky index, calendar and wind direction cycles | `features_table.parquet`, `features.json` |
| 7 | `03_models.ipynb` | Scores the two benchmarks, then tunes and scores an elastic net (the linear reference) and a random forest (the product), on time-ordered validation folds inside the training period. The test period is not opened | `model_settings.json`, `cv_predictions.parquet`, `report/figures/*.png` |
| 8 | `04_evaluation.ipynb` | Scores the test period: trains the forest and the elastic net once with the settings from step 7 on the whole training period, scores them and the two benchmarks on the test year, tests whether the differences are statistically significant, and converts the errors into mis-sold MWh. Also checks monthly retraining, separately | `test_predictions.parquet`, `test_scores.json`, `report/figures/test_*.png` |

**Two weather files.** `weather_belgium.parquet` is close to the weather that actually happened, because it is built from the first few hours of every forecast. A trader deciding at 11:00 for the next day does not have that. `weather_belgium_dayahead.parquet` holds the forecast as it stood the morning before, which is what the trader really sees, but it only exists from March 2024. The model is therefore trained and tested on the day-ahead file: `01_prepare_data.ipynb` builds `model_table.parquet` from it. The older file is kept only to measure how much accuracy is lost a day ahead.

Steps 3 and 4 are exploration and can be skipped when rerunning. The exploration notebooks are in the `exploration` folder, apart from the four numbered notebooks of the pipeline. They read the data files from the main folder, so run them from where they are. Step 5 is the start of the modelling pipeline: every later notebook reads `model_table.parquet` (also in the repository), not the raw files.

`exploration/analyse_solar_weather.ipynb` is an earlier exploratory analysis of weather against output for Antwerp. It uses the older weather file, so its numbers no longer describe the model table: `exploration/explore_model_table.ipynb` replaces it. It is kept for reference.

### Rules for steps 7 and 8

- `04_evaluation.ipynb` is the last step. Nothing is tuned in it, and nothing may be tuned after looking at its results.
- The forest's settings (`max_features = 1/3`, `min_samples_leaf = 20`, day-of-year inputs dropped) were chosen on 25 November 2026, before the test period was first scored, and are fixed in `03_models.ipynb`. The notebook still runs the whole tuning grid and stops with an error if the fixed settings fall more than 0.05 points of MAE behind the best of the grid.
- The elastic net was added afterwards as a comparison. It is tuned on the validation folds only, and it is not the product whatever its test score.
- If `03_models.ipynb` is rerun, rerun `04_evaluation.ipynb` after it.

**Not part of the pipeline.** `download_weather_tigge.py`, `build_weather_tigge.py` and `download_tigge_test.py` explored an older archive of day-ahead forecasts (ECMWF TIGGE) as a way to extend the history. Nothing else depends on them. They are the only scripts that need `cdsapi`, `eccodes` and an ECMWF account.

**Working area: Antwerp.** The project covers the province of Antwerp only. Every notebook has a `PROVINCE = "Antwerp"` setting near the top and runs its analysis on that area. The Elia file and the older weather file hold all eleven areas. The day-ahead weather file and `model_table.parquet` hold Antwerp only for now: to work on another area, download its day-ahead weather first (`python download_weather_dayahead.py --regions all`) and rerun `01_prepare_data.ipynb`.

**Small differences on rerun.** Rerunning the notebooks with other versions of Python or scikit-learn can change the forest's scores in the third decimal. The numbers in this file and in the report come from one run (Python 3.12).

## Files

### Report and presentations

| File | Content |
|---|---|
| `report/report.tex`, `report/report.pdf` | The written report. Compile with `pdflatex report.tex`, twice, from the `report` folder |
| `report/figures/` | The figures of the report, written by `03_models.ipynb` and `04_evaluation.ipynb` |
| `report/Heliocast Sales Pitch_ Commercial Value & Client Solution.pdf` | Slides of the sales team |
| `report/Heliocast Quant Presentation.pptx` | Slides of the quant team, current version (editable) |
| `report/Heliocast Quant Presentation_ Methods, Validation and Results.pdf` | Slides of the quant team, earlier version |

### Data

| File | Source | Content | In the repository? |
|---|---|---|---|
| `ods032.parquet` | [Elia Open Data, dataset ods032](https://opendata.elia.be/explore/dataset/ods032/information/) | Solar generation, Elia's forecasts and monitored capacity. Quarter-hourly, 14 areas, to 25 October 2026 | No (too large). Run step 1 |
| `weather_belgium.parquet` | [Open-Meteo Historical Forecast API](https://open-meteo.com/en/docs/historical-forecast-api), ECMWF IFS HRES model (9 km) | 16 weather variables, hourly, 11 areas, January 2021 to 25 October 2026 | Yes |
| `weather_belgium_dayahead.parquet` | [Open-Meteo Single Runs API](https://open-meteo.com/en/docs/single-runs-api), ECMWF IFS HRES model (9 km) | The same 16 weather variables, as forecast at midnight UTC the day before delivery. Hourly, Antwerp only, 15 March 2024 to 25 October 2026 | Yes |
| `model_table.parquet` | Built by `01_prepare_data.ipynb` | One row per area per hour from 15 March 2024, Antwerp only for now: target, 18 raw features (weather as forecast the day before), Elia benchmark, daylight and split flags | Yes |
| `features_table.parquet`, `features.json` | Built by `02_features.ipynb` | The model table for the working area with the engineered inputs added, and the list of model inputs | Yes |
| `model_settings.json` | Built by `03_models.ipynb` | Settings and inputs of the random forest and of the elastic net, and their validation scores | Yes |
| `cv_predictions.parquet` | Built by `03_models.ipynb` | One row per validation hour: measured load factor and the four forecasts | Yes |
| `test_predictions.parquet` | Built by `04_evaluation.ipynb` | One row per test hour: measured load factor and the four forecasts | Yes |
| `test_scores.json` | Built by `04_evaluation.ipynb` | Test scores, statistical tests and mis-sold energy, as used in the report | Yes |

**Column names are the source names, unchanged.** Elia columns are named as in the Elia download (`datetime`, `region`, `measured`, `monitoredcapacity`, `dayahead11hforecast`, ...). Weather columns are named as in the Open-Meteo API (`time`, `shortwave_radiation`, `cloud_cover`, `temperature_2m`, ...). The weather file adds `region`, `latitude` and `longitude` to say which point each row belongs to. `model_table.parquet` adds three columns: `lf`, `is_daylight` and `split`.

The target is the load factor `lf`: `measured` divided by `monitoredcapacity`. The sample starts on 15 March 2024, the first day covered by the day-ahead weather forecasts. The `split` column marks the last twelve months (from 26 October 2025) as test and everything before as train. This cut is final: the test period has been scored with it.

Weather data by Open-Meteo.com, licensed under CC BY 4.0.

## Known data issues

- **Elia, March 2022:** in Brussels, `measured` exceeds `monitoredcapacity` on 21 to 24 March 2022, because output was rescaled four days before the capacity figure was updated. Antwerp never exceeds its capacity.
- **Elia, small gaps:** the 23:45 reading is missing on every day from mid November 2022 to mid October 2024. All are night values, kept as zero.
- **Elia, capacity corrections:** `monitoredcapacity` moves in small monthly steps with a few large corrections (for Antwerp: 25 March 2022, 1 February 2023, 1 November 2023, 23 May 2024, and a reversal on 20 June 2024). `measured` is scaled up to this capacity, so it steps on the same dates. The load factor stays consistent, except for a few days around a correction when the two are updated on different dates (Antwerp: 21 to 24 March 2022, and probably 23 to 25 May 2024).
- **Weather, one model:** the weather file is requested from a single named model, ECMWF IFS HRES (9 km), set as `MODEL` in `download_weather.py`. Without a named model, Open-Meteo returns its "best match", which for Belgium switched from ECMWF to the Dutch KNMI model on 26 June 2024. That switch changed the level of wind speed and the character of the cloud layers, and produced corrupted humidity values on 26 to 28 June 2024. Do not download weather by hand from the website without selecting the same model.
- **Older weather file is a short-range forecast.** `weather_belgium.parquet` comes from an Open-Meteo archive that stitches together the first hours of each model run, so it is more accurate than what was known the day before delivery. For that reason it is no longer used for modelling. `weather_belgium_dayahead.parquet` replaces it.
- **Day-ahead weather, short history:** day-ahead forecasts are archived from 14 March 2024 only, so the sample is about two and a half years and each season appears two or three times.
- **Day-ahead weather, one older forecast:** for delivery day 24 June 2026 the forecast of the morning before is incomplete in the archive, so the download script uses the forecast of one day earlier. It prints a note when it does this.
- **Day-ahead weather, model upgrade:** ECMWF moved to a new version of its forecasting system on 12 May 2026, inside the current test period. Section 8 of `exploration/explore_weather_dayahead.ipynb` compares the same months across years.

## Working together

- Run `git pull` before starting, and push small commits often.
- Avoid two people editing the same notebook at the same time. Put shared functions in `.py` files.
- Never commit the Elia parquet files. `.gitignore` already excludes them.
