Ammonium (NH₄⁺) is an important indicator of water quality because elevated concentrations can reflect organic pollution, wastewater discharge, and changes in aquatic ecosystem conditions. Monitoring ammonium concentrations along a river over time is therefore essential for understanding spatial and seasonal patterns and for identifying potential periods of elevated pollution. However, water-quality monitoring data are often irregular, contain missing observations, and may include extreme values caused by measurement errors or genuine pollution events. These characteristics make forecasting future ammonium concentrations a challenging time-series problem.

<html>
<body>
<!--StartFragment-->

</blockquote><hr>

<h2>Table of Contents</h2>

<ol>
<li><p><a href="#1-project-overview">Project Overview</a></p></li>
<li><p><a href="#2-research-motivation">Research Motivation</a></p></li>
<li><p><a href="#3-project-objectives">Project Objectives</a></p></li>
<li><p><a href="#4-methodological-framework">Methodological Framework</a></p></li>
<li><p><a href="#5-dataset-structure">Dataset Structure</a></p></li>
<li><p><a href="#6-data-validation-and-quality-control">Data Validation and Quality Control</a></p></li>
<li><p><a href="#7-outlier-detection-and-treatment">Outlier Detection and Treatment</a></p></li>
<li><p><a href="#8-exploratory-data-analysis">Exploratory Data Analysis</a></p></li>
<li><p><a href="#9-temporal-aggregation-and-time-series-construction">Temporal Aggregation and Time-Series Construction</a></p></li>
<li><p><a href="#10-feature-engineering">Feature Engineering</a></p></li>
<li><p><a href="#11-forecasting-models">Forecasting Models</a></p></li>
<li><p><a href="#12-time-aware-backtesting">Time-Aware Backtesting</a></p></li>
<li><p><a href="#13-model-evaluation-and-selection">Model Evaluation and Selection</a></p></li>
<li><p><a href="#14-uncertainty-quantification">Uncertainty Quantification</a></p></li>
<li><p><a href="#15-threshold-exceedance-analysis">Threshold Exceedance Analysis</a></p></li>
<li><p><a href="#16-station-freshness-and-forecast-eligibility">Station Freshness and Forecast Eligibility</a></p></li>
<li><p><a href="#17-monthly-and-quarterly-forecasting">Monthly and Quarterly Forecasting</a></p></li>
<li><p><a href="#18-diagnostic-visualization">Diagnostic Visualization</a></p></li>
<li><p><a href="#19-future-forecasting">Future Forecasting</a></p></li>
<li><p><a href="#20-output-structure">Output Structure</a></p></li>
<li><p><a href="#21-excel-results-workbook">Excel Results Workbook</a></p></li>
<li><p><a href="#22-software-architecture">Software Architecture</a></p></li>
<li><p><a href="#23-reproducibility">Reproducibility</a></p></li>
<li><p><a href="#24-limitations-and-methodological-considerations">Limitations and Methodological Considerations</a></p></li>
<li><p><a href="#25-recommended-result-interpretation">Recommended Result Interpretation</a></p></li>
<li><p><a href="#26-technical-formulation">Technical Formulation</a></p></li>
<li><p><a href="#27-project-strengths">Project Strengths</a></p></li>
<li><p><a href="#28-potential-future-improvements">Potential Future Improvements</a></p></li>
<li><p><a href="#29-conclusion">Conclusion</a></p></li>
</ol>

<hr>

<h1>1. Project Overview</h1>

<p><strong>Spatiotemporal Forecasting of River Ammonium Concentrations</strong> is an end-to-end statistical and machine-learning framework for analyzing and forecasting ammonium (NH4) concentrations in river water using historical environmental monitoring data.</p>

<p>The project addresses a practical problem in environmental data science: water-quality observations are rarely collected as a perfectly regular time series. Monitoring stations may have different sampling frequencies, irregular observation dates, missing values, extreme measurements, and substantial seasonal variation.</p>

<p>Instead of treating forecasting as a single machine-learning task, this project implements a complete analytical pipeline:</p>

<ul>
<li>Data acquisition and preparation</li>
<li>Data quality assessment and preprocessing</li>
<li>Exploratory analysis of water-quality variables</li>
<li>Temporal and spatial pattern analysis</li>
<li>Feature engineering</li>
<li>Statistical baseline modeling</li>
<li>Supervised machine-learning modeling</li>
<li>Model evaluation and comparison</li>
<li>Ammonium concentration forecasting</li>
<li>Interpretation of model behavior and environmental patterns</li>
</ul>

<h2>Data Source and Acknowledgements</h2>

<p>The water-quality monitoring data used in this project were obtained from public Ukrainian government data sources:</p>

<ul>
<li>
<strong>State Water Resources Agency of Ukraine</strong><br>
<a href="https://www.davr.gov.ua/">https://www.davr.gov.ua/</a>
</li>
<li>
<strong>Unified State Open Data Web Portal of Ukraine</strong><br>
<a href="https://data.gov.ua/">https://data.gov.ua/</a>
</li>
</ul>

<p>I would like to thank the <strong>State Water Resources Agency of Ukraine</strong> for collecting and maintaining the environmental monitoring data used in this project, and the <strong>Unified State Open Data Web Portal of Ukraine</strong> for providing public access to government datasets.</p>

<p>The dataset is used for <strong>research, analytical, and educational purposes</strong>. The original data sources should be consulted for the authoritative and most up-to-date versions of the monitoring data.</p>
<pre><code class="language-text">Raw Monitoring Data
        │
        ▼
Data Validation &amp; Quality Control
        │
        ▼
Outlier Detection &amp; Treatment
        │
        ▼
Station-Level Exploratory Analysis
        │
        ▼
Temporal Aggregation
        │
        ▼
Log Transformation
        │
        ▼
Seasonality &amp; Climatology
        │
        ▼
Feature Engineering
        │
        ▼
Forecasting Models
        │
        ▼
Rolling-Origin Backtesting
        │
        ▼
Model Evaluation
        │
        ▼
Primary Model Selection
        │
        ├───────────────┐
        ▼               ▼
Prediction         Threshold
Intervals          Analysis
        │               │
        └───────┬───────┘
                ▼
        Future Forecasts
</code></pre><p>Two supervised-learning approaches are evaluated:</p><ul><li><p><strong>Ridge Regression</strong></p></li><li><p><strong>HistGradientBoostingRegressor</strong></p></li></ul><p>The models are evaluated using historical out-of-sample forecasting experiments rather than random train-test splitting. This preserves the temporal structure of the environmental data and provides a more realistic estimate of future forecasting performance.</p><p>The framework supports both <strong>monthly</strong> and <strong>quarterly</strong> forecasting.</p><hr><h1>2. Research Motivation</h1><h2>2.1 Environmental monitoring is inherently spatiotemporal</h2><p>River water quality varies across both <strong>time</strong> and <strong>location</strong>.</p><p>Each monitoring station represents a specific spatial position along the river, while repeated measurements at that station describe how water quality changes over time.</p><p>Consequently, NH4 forecasting must account for several interacting characteristics:</p><ul><li><p>temporal dependence;</p></li><li><p>seasonal variation;</p></li><li><p>spatial differences between stations;</p></li><li><p>irregular sampling;</p></li><li><p>missing observations;</p></li><li><p>extreme concentrations;</p></li><li><p>changes in monitoring frequency.</p></li></ul><p>A forecasting system that ignores these properties may produce artificially optimistic evaluation results or forecasts that are difficult to interpret operationally.</p><h2>2.2 Challenges in environmental observations</h2><p>Real-world monitoring datasets may contain:</p><ul><li><p>missing values;</p></li><li><p>irregular sampling intervals;</p></li><li><p>duplicated records;</p></li><li><p>invalid dates;</p></li><li><p>non-numeric measurements;</p></li><li><p>zero concentrations;</p></li><li><p>extreme observations;</p></li><li><p>stations with different monitoring frequencies;</p></li><li><p>seasonal effects;</p></li><li><p>temporal autocorrelation;</p></li><li><p>spatial relationships between stations.</p></li></ul><p>An important methodological consideration is that an extreme observation should <strong>not automatically be interpreted as an error</strong>.</p><p>A high NH4 concentration may represent:</p><ul><li><p>a genuine pollution event;</p></li><li><p>episodic discharge;</p></li><li><p>unusual hydrological conditions;</p></li><li><p>or an actual environmental anomaly.</p></li></ul><p>Therefore, the pipeline emphasizes <strong>robust detection and controlled treatment of extreme observations rather than indiscriminate deletion</strong>.</p><hr><h1>3. Project Objectives</h1><p>The project is designed around seven primary objectives.</p><h2>3.1 Data Quality Control</h2><p>Identify invalid or unusable observations while preserving potentially meaningful environmental extremes.</p><h2>3.2 NH4 Dynamics Analysis</h2><p>Characterize:</p><ul><li><p>concentration distributions;</p></li><li><p>temporal patterns;</p></li><li><p>seasonality;</p></li><li><p>autocorrelation;</p></li><li><p>station-level differences;</p></li><li><p>and cross-station relationships.</p></li></ul><h2>3.3 Forecasting Dataset Construction</h2><p>Transform irregular environmental observations into structured monthly and quarterly time series suitable for supervised forecasting.</p><h2>3.4 Model Comparison</h2><p>Compare Ridge Regression and HistGradientBoosting under the same forecasting and validation framework.</p><h2>3.5 Forecast Uncertainty Quantification</h2><p>Construct empirical prediction intervals representing uncertainty around future point forecasts.</p><p>The implementation produces:</p><ul><li><p>80% prediction intervals;</p></li><li><p>95% prediction intervals.</p></li></ul><h2>3.6 Threshold Exceedance Detection</h2><p>Evaluate the ability of the forecasting system to identify NH4 concentrations exceeding the predefined threshold:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>0.5</mn><mtext>  </mtext><mi>m</mi><mi>g</mi><mi mathvariant="normal">/</mi><mi>d</mi><msup><mi>m</mi><mn>3</mn></msup></mrow><annotation encoding="application/x-tex">0.5\;mg/dm^3</annotation></semantics></math></span><p>The analysis includes classification metrics such as:</p><ul><li><p>Precision;</p></li><li><p>Recall;</p></li><li><p>F1-score.</p></li></ul><h2>3.7 Operational Forecasting</h2><p>Generate future NH4 forecasts for stations that contain sufficiently recent observations and satisfy the forecasting eligibility criteria.</p><hr><h1>4. Methodological Framework</h1><p>The complete methodology consists of several sequential stages.</p><h3>Stage 1 — Data Validation</h3><p>Raw observations are inspected for structural and numerical validity.</p><h3>Stage 2 — Robust Outlier Handling</h3><p>Potentially abnormal measurements are identified and handled using robust statistical procedures.</p><h3>Stage 3 — Exploratory Data Analysis</h3><p>The spatial, temporal, and statistical structure of NH4 is investigated.</p><h3>Stage 4 — Temporal Aggregation</h3><p>Observations are transformed into regular monthly or quarterly time series.</p><h3>Stage 5 — Transformation</h3><p>NH4 concentrations are transformed using:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>L</mi><mi>t</mi></msub><mo>=</mo><mi>log</mi><mo>⁡</mo><mo stretchy="false">(</mo><mn>1</mn><mo>+</mo><mi>N</mi><mi>H</mi><msub><mn>4</mn><mi>t</mi></msub><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">L_t = \log(1 + NH4_t)</annotation></semantics></math></span><p>This transformation reduces the influence of strong right-skewness and allows zero concentrations to remain valid.</p><h3>Stage 6 — Seasonal Representation</h3><p>Seasonal climatology and anomalies are constructed to separate recurring seasonal behavior from deviations from typical conditions.</p><h3>Stage 7 — Feature Engineering</h3><p>Temporal, seasonal, spatial, persistence, and rolling-window features are constructed.</p><h3>Stage 8 — Model Training</h3><p>Ridge Regression and HistGradientBoosting are trained using the forecasting feature set.</p><h3>Stage 9 — Rolling-Origin Backtesting</h3><p>Historical forecasting situations are simulated to evaluate genuine out-of-sample performance.</p><h3>Stage 10 — Model Selection</h3><p>The primary model is selected according to the predefined evaluation criterion based on mean MAE across forecast horizons.</p><h3>Stage 11 — Uncertainty Estimation</h3><p>Historical out-of-sample forecast errors are used to construct empirical prediction intervals.</p><h3>Stage 12 — Threshold Analysis</h3><p>Forecasts are evaluated in terms of their ability to identify concentrations above the predefined threshold.</p><h3>Stage 13 — Future Forecasting</h3><p>The selected forecasting framework is applied to eligible stations to generate future predictions.</p><hr><h1>5. Dataset Structure</h1><p>The forecasting pipeline requires at least four core variables.</p>
Column | Description
-- | --
ID_Station | Monitoring station identifier
Date | Date of water-quality observation
NH4 | Measured ammonium concentration
Distance | Station distance along the river

<p>The <code inline="">Distance</code> variable provides a simple spatial representation of station position and can therefore be incorporated into the forecasting feature set.</p><hr><h1>6. Data Validation and Quality Control</h1><p>Data quality control is performed before statistical analysis and model development.</p><p>The preprocessing stage is responsible for identifying observations that cannot be reliably used by subsequent analytical procedures.</p><p>Typical validation checks include:</p><ul><li><p>date validity;</p></li><li><p>numeric conversion;</p></li><li><p>missing values;</p></li><li><p>duplicated observations;</p></li><li><p>invalid measurements;</p></li><li><p>station identification;</p></li><li><p>temporal consistency;</p></li><li><p>and basic structural integrity.</p></li></ul><p>The objective is not to maximize the number of removed observations.</p><p>Instead, the objective is to establish a dataset in which:</p><blockquote><p><strong>observations used by the forecasting system satisfy explicit and reproducible validity criteria.</strong></p></blockquote><p>Every important cleaning operation is recorded in the generated cleaning log, allowing preprocessing decisions to be reviewed after model execution.</p><hr><h1>7. Outlier Detection and Treatment</h1><p>Environmental datasets frequently contain observations that are substantially different from the typical distribution.</p><p>The project therefore distinguishes between:</p><ol><li><p><strong>statistical extremeness</strong>, and</p></li><li><p><strong>data invalidity</strong>.</p></li></ol><p>These concepts should not be treated as equivalent.</p><p>An observation can be statistically extreme while still representing a genuine environmental event.</p><p>The pipeline therefore uses robust outlier detection and controlled treatment rather than automatically deleting all extreme values.</p><p>Winsorization is used where appropriate to limit the influence of extreme observations on model estimation.</p><p>This approach provides a compromise between:</p><ul><li><p>preserving environmental information;</p></li><li><p>and preventing a small number of extreme observations from dominating the statistical model.</p></li></ul><p>Outlier information is also retained in reporting tables so that the analyst can inspect the affected stations.</p><hr><h1>8. Exploratory Data Analysis</h1><p>Exploratory analysis is performed before forecasting to understand the structure of the monitoring system.</p><h2>8.1 Availability Analysis</h2><p>The availability heatmap shows the distribution of observations across:</p><ul><li><p>stations;</p></li><li><p>and time.</p></li></ul><p>This helps identify:</p><ul><li><p>sparse stations;</p></li><li><p>monitoring gaps;</p></li><li><p>changes in sampling frequency;</p></li><li><p>and periods with insufficient observations.</p></li></ul><h2>8.2 River Profile</h2><p>The river profile visualizes station locations according to their distance along the river.</p><p>This provides spatial context for subsequent station-level analysis.</p><h2>8.3 Distribution Analysis</h2><p>NH4 distributions are examined to identify:</p><ul><li><p>skewness;</p></li><li><p>concentration ranges;</p></li><li><p>extreme observations;</p></li><li><p>and differences between stations.</p></li></ul><h2>8.4 Temporal Analysis</h2><p>Monthly time-series plots are used to examine:</p><ul><li><p>long-term trends;</p></li><li><p>temporal variability;</p></li><li><p>anomalous periods;</p></li><li><p>and possible structural changes.</p></li></ul><h2>8.5 Seasonal Analysis</h2><p>Seasonal boxplots and month-level summaries reveal recurring annual patterns.</p><h2>8.6 Autocorrelation</h2><p>Autocorrelation analysis examines whether current NH4 concentrations are related to previous observations.</p><p>This provides empirical motivation for lag-based forecasting features.</p><h2>8.7 Cross-Station Correlation</h2><p>Cross-station correlation analysis investigates whether monitoring stations exhibit related concentration patterns.</p><p>Such relationships can provide evidence for spatial dependence within the river system.</p><hr><h1>9. Temporal Aggregation and Time-Series Construction</h1><p>Raw monitoring data may contain observations at irregular dates.</p><p>Machine-learning forecasting requires a structured temporal representation.</p><p>The pipeline therefore aggregates observations into two possible temporal resolutions:</p><ul><li><p><strong>monthly</strong>;</p></li><li><p><strong>quarterly</strong>.</p></li></ul><p>The choice of resolution depends on the availability and density of monitoring observations.</p><p>The resulting time series provide a common temporal structure for:</p><ul><li><p>feature generation;</p></li><li><p>model training;</p></li><li><p>backtesting;</p></li><li><p>and future forecasting.</p></li></ul><hr><h1>10. Feature Engineering</h1><p>Feature engineering converts the historical monitoring record into predictive information.</p><h2>10.1 Log Transformation</h2><p>The concentration is transformed as:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>L</mi><mi>t</mi></msub><mo>=</mo><mi>log</mi><mo>⁡</mo><mo stretchy="false">(</mo><mn>1</mn><mo>+</mo><msub><mi>X</mi><mi>t</mi></msub><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">L_t = \log(1 + X_t)</annotation></semantics></math></span><p>where:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>X</mi><mi>t</mi></msub><mo>=</mo><mi>N</mi><mi>H</mi><msub><mn>4</mn><mi>t</mi></msub></mrow><annotation encoding="application/x-tex">X_t = NH4_t</annotation></semantics></math></span><p>The inverse transformation is:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mover accent="true"><mrow><mi>N</mi><mi>H</mi><mn>4</mn></mrow><mo stretchy="true">^</mo></mover><mrow><mi>t</mi><mo>+</mo><mi>h</mi></mrow></msub><mo>=</mo><msup><mi>e</mi><msub><mover accent="true"><mi>L</mi><mo stretchy="true">^</mo></mover><mrow><mi>t</mi><mo>+</mo><mi>h</mi></mrow></msub></msup><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">\widehat{NH4}_{t+h} = e^{\widehat{L}_{t+h}} - 1</annotation></semantics></math></span><hr><h2>10.2 Seasonal Climatology</h2><p>A seasonal climatology represents the typical transformed concentration associated with a given season.</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>C</mi><mi>t</mi></msub><mo>=</mo><mi>E</mi><mo stretchy="false">[</mo><msub><mi>L</mi><mi>t</mi></msub><mo>∣</mo><mi>S</mi><mi>e</mi><mi>a</mi><mi>s</mi><mi>o</mi><msub><mi>n</mi><mi>t</mi></msub><mo stretchy="false">]</mo></mrow><annotation encoding="application/x-tex">C_t = E[L_t \mid Season_t]</annotation></semantics></math></span><p>This provides a baseline representation of expected seasonal behavior.</p><hr><h2>10.3 Seasonal Anomaly</h2><p>The anomaly is defined as:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>A</mi><mi>t</mi></msub><mo>=</mo><msub><mi>L</mi><mi>t</mi></msub><mo>−</mo><msub><mi>C</mi><mi>t</mi></msub></mrow><annotation encoding="application/x-tex">A_t = L_t - C_t</annotation></semantics></math></span><p>The anomaly therefore measures how far the current transformed concentration deviates from its typical seasonal level.</p><hr><h2>10.4 Lag Features</h2><p>Historical anomalies are included as predictive variables:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>A</mi><mrow><mi>t</mi><mo>−</mo><mn>1</mn></mrow></msub><mo separator="true">,</mo><msub><mi>A</mi><mrow><mi>t</mi><mo>−</mo><mn>2</mn></mrow></msub><mo separator="true">,</mo><mo>…</mo></mrow><annotation encoding="application/x-tex">A_{t-1}, A_{t-2}, \ldots</annotation></semantics></math></span><p>These variables allow the model to capture temporal dependence.</p><hr><h2>10.5 Rolling Features</h2><p>Rolling statistics summarize recent historical behavior.</p><p>Examples include:</p><ul><li><p>rolling mean;</p></li><li><p>rolling variability;</p></li><li><p>recent concentration behavior.</p></li></ul><p>Rolling features help represent local temporal conditions rather than relying exclusively on individual lag observations.</p><hr><h2>10.6 Seasonal Features</h2><p>Season information allows the model to distinguish between different parts of the annual cycle.</p><hr><h2>10.7 Spatial Features</h2><p><code inline="">Distance</code> provides a spatial representation of station location along the river.</p><p>This allows the model to incorporate spatial variation between monitoring locations.</p><hr><h2>10.8 Baseline Features</h2><p>The forecasting framework also incorporates baseline concepts such as:</p><ul><li><p>persistence;</p></li><li><p>seasonal naive forecasting;</p></li><li><p>climatology.</p></li></ul><p>These baselines are important because machine-learning performance should be interpreted relative to simple forecasting strategies.</p><hr><h1>11. Forecasting Models</h1><p>Two primary supervised-learning models are evaluated.</p><h2>11.1 Ridge Regression</h2><p>Ridge Regression is a regularized linear regression model.</p><p>Conceptually, it estimates:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mover accent="true"><mi>y</mi><mo>^</mo></mover><mo>=</mo><msub><mi>β</mi><mn>0</mn></msub><mo>+</mo><msub><mi>β</mi><mn>1</mn></msub><msub><mi>X</mi><mn>1</mn></msub><mo>+</mo><mo>⋯</mo><mo>+</mo><msub><mi>β</mi><mi>p</mi></msub><msub><mi>X</mi><mi>p</mi></msub></mrow><annotation encoding="application/x-tex">\hat{y} = \beta_0 + \beta_1X_1 + \cdots + \beta_pX_p</annotation></semantics></math></span><p>while applying L2 regularization to the coefficients.</p><p>Its main characteristics are:</p><ul><li><p>linear relationships;</p></li><li><p>coefficient regularization;</p></li><li><p>relatively stable estimation;</p></li><li><p>low model complexity;</p></li><li><p>strong interpretability compared with nonlinear tree models.</p></li></ul><p>Ridge provides an important linear benchmark for the forecasting problem.</p><hr><h2>11.2 HistGradientBoosting</h2><p><code inline="">HistGradientBoostingRegressor</code> is a histogram-based gradient boosting model based on decision trees.</p><p>Unlike Ridge Regression, it can model nonlinear relationships and interactions between features.</p><p>This makes it suitable for situations where:</p><ul><li><p>lag effects are nonlinear;</p></li><li><p>seasonal effects interact with other variables;</p></li><li><p>spatial and temporal features interact;</p></li><li><p>relationships cannot be adequately represented by a linear function.</p></li></ul><p>The model uses:</p><pre><code class="language-python">random_state=0
</code></pre><p>to improve reproducibility between repeated executions under the same computational environment.</p><hr><h2>11.3 Why Compare Two Model Families?</h2><p>The objective is not to assume that a more complex model must outperform a simpler model.</p><p>Instead, the project compares:</p><pre><code class="language-text">Ridge Regression
      │
      │ Linear relationship
      │ Regularization
      ▼
Historical features

versus

HistGradientBoosting
      │
      │ Nonlinear relationships
      │ Feature interactions
      ▼
Historical features
</code></pre><p>Both models are evaluated using the same historical backtesting framework.</p><p>Model selection is therefore based on empirical forecasting performance rather than model complexity.</p><hr><h1>12. Time-Aware Backtesting</h1><h2>12.1 Why Random Train-Test Splitting Is Inappropriate</h2><p>A random split can mix observations from different points in time.</p><p>For example:</p><pre><code class="language-text">Historical Data
──────────────────────────────────────► Time

Training:   ███ ███ ███ ███
Testing:       ███ ███
</code></pre><p>This can allow information from later periods to influence model training.</p><p>Such leakage can result in overly optimistic performance estimates.</p><hr><h2>12.2 Rolling-Origin Evaluation</h2><p>The project therefore uses rolling-origin backtesting.</p><p>Conceptually:</p><pre><code class="language-text">Fold 1

TRAIN ───────────────► TEST
████████████████████   ███


Fold 2

TRAIN ───────────────────► TEST
███████████████████████    ███


Fold 3

TRAIN ───────────────────────► TEST
███████████████████████████    ███
</code></pre><p>At every evaluation point:</p><ol><li><p>only historical observations available at that time are used for training;</p></li><li><p>the model predicts a future period;</p></li><li><p>the prediction is compared with the actual observation;</p></li><li><p>the forecasting origin moves forward;</p></li><li><p>the process is repeated.</p></li></ol><p>This reproduces the conditions of real forecasting more closely than random cross-validation.</p><hr><h1>13. Model Evaluation and Selection</h1><p>The forecasting system evaluates multiple dimensions of predictive performance.</p><h2>13.1 Mean Absolute Error</h2><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>M</mi><mi>A</mi><mi>E</mi><mo>=</mo><mfrac><mn>1</mn><mi>n</mi></mfrac><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>n</mi></munderover><mi mathvariant="normal">∣</mi><msub><mi>y</mi><mi>i</mi></msub><mo>−</mo><msub><mover accent="true"><mi>y</mi><mo>^</mo></mover><mi>i</mi></msub><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">MAE = \frac{1}{n} \sum_{i=1}^{n} |y_i-\hat{y}_i|</annotation></semantics></math></span><p>MAE measures the average absolute difference between predictions and observations.</p><hr><h2>13.2 Root Mean Squared Error</h2><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>R</mi><mi>M</mi><mi>S</mi><mi>E</mi><mo>=</mo><msqrt><mrow><mfrac><mn>1</mn><mi>n</mi></mfrac><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>n</mi></munderover><mo stretchy="false">(</mo><msub><mi>y</mi><mi>i</mi></msub><mo>−</mo><msub><mover accent="true"><mi>y</mi><mo>^</mo></mover><mi>i</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup></mrow></msqrt></mrow><annotation encoding="application/x-tex">RMSE = \sqrt{ \frac{1}{n} \sum_{i=1}^{n} (y_i-\hat{y}_i)^2 }</annotation></semantics></math></span><p>RMSE gives greater weight to large prediction errors.</p><hr><h2>13.3 Coefficient of Determination</h2><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mi>R</mi><mn>2</mn></msup><mo>=</mo><mn>1</mn><mo>−</mo><mfrac><mrow><munder><mo>∑</mo><mi>i</mi></munder><mo stretchy="false">(</mo><msub><mi>y</mi><mi>i</mi></msub><mo>−</mo><msub><mover accent="true"><mi>y</mi><mo>^</mo></mover><mi>i</mi></msub><msup><mo stretchy="false">)</mo><mn>2</mn></msup></mrow><mrow><munder><mo>∑</mo><mi>i</mi></munder><mo stretchy="false">(</mo><msub><mi>y</mi><mi>i</mi></msub><mo>−</mo><mover accent="true"><mi>y</mi><mo>ˉ</mo></mover><msup><mo stretchy="false">)</mo><mn>2</mn></msup></mrow></mfrac></mrow><annotation encoding="application/x-tex">R^2 = 1- \frac{ \sum_i(y_i-\hat{y}_i)^2 }{ \sum_i(y_i-\bar{y})^2 }</annotation></semantics></math></span><p>R² provides information about the proportion of observed variance explained by the predictions under the evaluation setting.</p><hr><h2>13.4 Bias</h2><p>Prediction error is defined as:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>E</mi><mi>r</mi><mi>r</mi><mi>o</mi><mi>r</mi><mo>=</mo><mi>P</mi><mi>r</mi><mi>e</mi><mi>d</mi><mi>i</mi><mi>c</mi><mi>t</mi><mi>i</mi><mi>o</mi><mi>n</mi><mo>−</mo><mi>O</mi><mi>b</mi><mi>s</mi><mi>e</mi><mi>r</mi><mi>v</mi><mi>a</mi><mi>t</mi><mi>i</mi><mi>o</mi><mi>n</mi></mrow><annotation encoding="application/x-tex">Error = Prediction - Observation</annotation></semantics></math></span><p>The sign of the error provides information about systematic:</p><ul><li><p>overprediction;</p></li><li><p>underprediction.</p></li></ul><hr><h2>13.5 Forecast Horizon</h2><p>Performance is evaluated separately by forecast horizon.</p><p>This is important because a model can behave differently when forecasting:</p><ul><li><p>one period ahead;</p></li><li><p>several periods ahead;</p></li><li><p>or further into the future.</p></li></ul><hr><h2>13.6 Station-Level Performance</h2><p>Metrics are also examined by monitoring station.</p><p>This allows the analysis to identify whether forecasting performance varies substantially across spatial locations.</p><hr><h2>13.7 Seasonal Performance</h2><p>Performance is evaluated by season to determine whether model accuracy changes during different parts of the annual cycle.</p><hr><h2>13.8 Primary Model Selection</h2><p>The primary forecasting model is selected using the predefined criterion:</p><blockquote><p><strong>lowest mean MAE across the evaluated forecast horizons.</strong></p></blockquote><p>The model is therefore selected based on out-of-sample evidence rather than being predetermined.</p><hr><h1>14. Uncertainty Quantification</h1><p>A point forecast alone does not fully describe forecasting uncertainty.</p><p>The project therefore produces empirical prediction intervals using historical out-of-sample forecast errors.</p><p>The system generates:</p><ul><li><p><strong>80% prediction intervals</strong>;</p></li><li><p><strong>95% prediction intervals</strong>.</p></li></ul><p>The interval estimation procedure is based on the empirical distribution of historical forecast residuals.</p><p>This approach provides a practical estimate of forecast uncertainty without requiring a fully probabilistic forecasting model.</p><hr><h2>14.1 Interval Coverage</h2><p>Empirical interval coverage is compared against nominal coverage.</p><p>For example:</p><ul><li><p>an 80% interval is expected to contain approximately 80% of relevant observations under stable conditions;</p></li><li><p>a 95% interval is expected to contain approximately 95%.</p></li></ul><p>The comparison helps identify whether the intervals are:</p><ul><li><p>too narrow;</p></li><li><p>too wide;</p></li><li><p>or reasonably calibrated.</p></li></ul><hr><h1>15. Threshold Exceedance Analysis</h1><p>In addition to continuous prediction accuracy, the project evaluates whether forecasts can identify potentially important concentration exceedances.</p><p>The current threshold is:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>N</mi><mi>H</mi><mn>4</mn><mo>&gt;</mo><mn>0.5</mn><mtext>  </mtext><mi>m</mi><mi>g</mi><mi mathvariant="normal">/</mi><mi>d</mi><msup><mi>m</mi><mn>3</mn></msup></mrow><annotation encoding="application/x-tex">NH4 &gt; 0.5\;mg/dm^3</annotation></semantics></math></span><p>Forecasts are converted into binary exceedance/non-exceedance outcomes.</p><p>The classification performance is evaluated using:</p><h3>Precision</h3><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>c</mi><mi>i</mi><mi>s</mi><mi>i</mi><mi>o</mi><mi>n</mi><mo>=</mo><mfrac><mrow><mi>T</mi><mi>P</mi></mrow><mrow><mi>T</mi><mi>P</mi><mo>+</mo><mi>F</mi><mi>P</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">Precision = \frac{TP}{TP+FP}</annotation></semantics></math></span><h3>Recall</h3><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>R</mi><mi>e</mi><mi>c</mi><mi>a</mi><mi>l</mi><mi>l</mi><mo>=</mo><mfrac><mrow><mi>T</mi><mi>P</mi></mrow><mrow><mi>T</mi><mi>P</mi><mo>+</mo><mi>F</mi><mi>N</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">Recall = \frac{TP}{TP+FN}</annotation></semantics></math></span><h3>F1-score</h3><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>F</mi><mn>1</mn><mo>=</mo><mn>2</mn><mfrac><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>c</mi><mi>i</mi><mi>s</mi><mi>i</mi><mi>o</mi><mi>n</mi><mo>×</mo><mi>R</mi><mi>e</mi><mi>c</mi><mi>a</mi><mi>l</mi><mi>l</mi></mrow><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>c</mi><mi>i</mi><mi>s</mi><mi>i</mi><mi>o</mi><mi>n</mi><mo>+</mo><mi>R</mi><mi>e</mi><mi>c</mi><mi>a</mi><mi>l</mi><mi>l</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">F1 = 2 \frac{Precision \times Recall} {Precision + Recall}</annotation></semantics></math></span><p>These metrics describe different aspects of threshold detection and should therefore be interpreted together.</p><p>Changing the threshold will change the resulting classification performance.</p><hr><h1>16. Station Freshness and Forecast Eligibility</h1><p>A forecasting model can produce technically valid predictions from historical data that are no longer representative of the current monitoring situation.</p><p>To reduce this risk, the pipeline checks the most recent observation date for every station.</p><p>Conceptually:</p><pre><code class="language-text">Latest station observation
            │
            ▼
Compare with reference date
            │
      ┌─────┴─────┐
      ▼           ▼
   Recent       Too old
      │           │
      ▼           ▼
 Forecast      Exclude
</code></pre><p>Stations whose latest observations are too old relative to the common reference date are excluded from future forecasting.</p><p>The excluded station and its latest observation date are recorded in the summary output.</p><p>This provides a practical safeguard against producing forecasts from stale monitoring information.</p><hr><h1>17. Monthly and Quarterly Forecasting</h1><p>The pipeline supports two temporal resolutions.</p><h2>17.1 Monthly Forecasting</h2><p>The monthly module uses:</p><pre><code class="language-python">MONTHLY_STATIONS
MONTHLY
</code></pre><p>and produces monthly NH4 forecasts.</p><p>Monthly forecasting provides finer temporal resolution and can preserve more short-term temporal information when observations are sufficiently dense.</p><hr><h2>17.2 Quarterly Forecasting</h2><p>The quarterly module uses:</p><pre><code class="language-python">QUARTERLY_STATIONS
QUARTERLY
</code></pre><p>and produces quarterly forecasts.</p><p>Quarterly aggregation can be useful when:</p><ul><li><p>monitoring is sparse;</p></li><li><p>monthly series contain excessive missingness;</p></li><li><p>or a lower temporal resolution better represents the available observations.</p></li></ul><hr><h2>17.3 Why Maintain Two Temporal Resolutions?</h2><p>Monitoring stations do not necessarily have identical sampling frequencies.</p><p>Using a single temporal resolution for all stations can introduce unnecessary missingness or discard useful information.</p><p>The project therefore maintains separate monthly and quarterly forecasting modules.</p><p>This design allows the forecasting framework to adapt to the temporal density of the monitoring network.</p><hr><h1>18. Diagnostic Visualization</h1><p>The pipeline automatically generates a collection of diagnostic figures.</p><h2>18.1 Metrics vs Horizon</h2><p>Displays:</p><ul><li><p>MAE;</p></li><li><p>RMSE;</p></li><li><p>R²;</p></li></ul><p>as a function of forecast horizon.</p><p>This reveals how predictive performance changes as the forecast moves further into the future.</p><hr><h2>18.2 Observed vs Predicted</h2><p>A scatter plot compares observed and predicted concentrations.</p><p>The ideal relationship is:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>d</mi><mi>i</mi><mi>c</mi><mi>t</mi><mi>i</mi><mi>o</mi><mi>n</mi><mo>=</mo><mi>O</mi><mi>b</mi><mi>s</mi><mi>e</mi><mi>r</mi><mi>v</mi><mi>a</mi><mi>t</mi><mi>i</mi><mi>o</mi><mi>n</mi></mrow><annotation encoding="application/x-tex">Prediction = Observation</annotation></semantics></math></span><p>Points close to the diagonal indicate smaller prediction errors.</p><hr><h2>18.3 Station × Horizon Heatmap</h2><p>Shows model performance across:</p><ul><li><p>monitoring stations;</p></li><li><p>forecast horizons.</p></li></ul><p>This helps identify spatial and horizon-specific differences in performance.</p><hr><h2>18.4 Error Distribution</h2><p>The error distribution is defined as:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>E</mi><mi>r</mi><mi>r</mi><mi>o</mi><mi>r</mi><mo>=</mo><mi>P</mi><mi>r</mi><mi>e</mi><mi>d</mi><mi>i</mi><mi>c</mi><mi>t</mi><mi>i</mi><mi>o</mi><mi>n</mi><mo>−</mo><mi>O</mi><mi>b</mi><mi>s</mi><mi>e</mi><mi>r</mi><mi>v</mi><mi>a</mi><mi>t</mi><mi>i</mi><mi>o</mi><mi>n</mi></mrow><annotation encoding="application/x-tex">Error = Prediction - Observation</annotation></semantics></math></span><p>The resulting boxplots can reveal:</p><ul><li><p>systematic bias;</p></li><li><p>outliers;</p></li><li><p>changing error variability;</p></li><li><p>differences between forecast horizons.</p></li></ul><hr><h2>18.5 Seasonal Error</h2><p>MAE is calculated separately by target season.</p><p>This helps determine whether the forecasting system behaves differently during different parts of the annual cycle.</p><hr><h2>18.6 Future Forecast Visualization</h2><p>The final forecast figure combines:</p><ul><li><p>recent observations;</p></li><li><p>point forecasts;</p></li><li><p>seasonal climatology;</p></li><li><p>80% prediction intervals;</p></li><li><p>95% prediction intervals;</p></li><li><p>the NH4 threshold.</p></li></ul><p>This provides a compact visual representation of both expected future concentration and forecast uncertainty.</p><hr><h1>19. Future Forecasting</h1><p>After model evaluation and primary-model selection, the forecasting pipeline generates future NH4 predictions for eligible monitoring stations.</p><p>The forecast process incorporates:</p><ol><li><p>the most recent available observations;</p></li><li><p>historical temporal features;</p></li><li><p>seasonal information;</p></li><li><p>spatial information;</p></li><li><p>the selected forecasting model;</p></li><li><p>empirical uncertainty estimates.</p></li></ol><p>The output is therefore not limited to a single predicted concentration.</p><p>It provides a structured forecast containing:</p><ul><li><p>future point estimates;</p></li><li><p>prediction intervals;</p></li><li><p>threshold information;</p></li><li><p>station identifiers;</p></li><li><p>forecast horizons.</p></li></ul><hr><h1>20. Output Structure</h1><p>The pipeline automatically generates an output directory:</p><pre><code class="language-text">outputs_nh4/
│
├── figures/
│   ├── 01_availability_heatmap.png
│   ├── 02_river_profile.png
│   ├── 03_distribution.png
│   ├── 04_timeseries_monthly.png
│   ├── 05_seasonality_boxplots.png
│   ├── 06_month_heatmap.png
│   ├── 07_acf.png
│   ├── 08_corr_heatmap.png
│   ├── monthly_metrics_vs_horizon.png
│   ├── monthly_scatter_obs_pred.png
│   ├── monthly_heat_mae.png
│   ├── monthly_heat_skill.png
│   ├── monthly_heat_r2.png
│   ├── monthly_backtest_timeseries.png
│   ├── monthly_error_by_horizon.png
│   ├── monthly_error_by_season.png
│   ├── monthly_exceed_metrics.png
│   ├── monthly_interval_coverage.png
│   ├── monthly_forecast.png
│   └── ...
│
├── tables/
│   ├── 01_cleaning_log.png
│   ├── 02_outliers_by_station.png
│   ├── 02_outliers_top40.png
│   ├── 03_station_summary.png
│   ├── monthly_metrics_by_horizon.png
│   ├── monthly_primary_station_h.png
│   ├── monthly_exceedance.png
│   ├── monthly_interval_coverage.png
│   ├── monthly_forecast_table.png
│   └── ...
│
├── nh4_results.xlsx
├── summary.txt
└── run.log
</code></pre><p>The output design separates:</p><ul><li><p>visualization;</p></li><li><p>tabular results;</p></li><li><p>numerical model outputs;</p></li><li><p>execution logs;</p></li><li><p>textual summaries.</p></li></ul><p>This makes the pipeline easier to inspect, archive, and reproduce.</p><hr><h1>21. Excel Results Workbook</h1><p>The generated Excel workbook contains detailed numerical results from the analysis.</p><p>Important preprocessing tables include:</p><pre><code class="language-text">01_cleaning_log
02_outliers_list
02_outliers_by_station
03_station_summary
04_month_means
04_corr_anomalies
</code></pre><p>Monthly forecasting outputs include:</p><pre><code class="language-text">monthly_backtest_preds
monthly_metrics_by_h
monthly_metrics_station_h
monthly_metrics_station
monthly_metrics_year
monthly_metrics_season
monthly_exceed_by_h
monthly_exceed_station
monthly_coverage
monthly_summary_by_h
monthly_forecast
</code></pre><p>Equivalent quarterly outputs are also generated.</p><p>The workbook therefore acts as the primary numerical record of the forecasting experiment.</p><hr><h1>22. Software Architecture</h1><p>The codebase is organized into functional modules.</p><h2>22.1 Data Loading</h2><pre><code class="language-python">load_and_filter()
</code></pre><p>Responsible for:</p><ul><li><p>loading data;</p></li><li><p>validating input;</p></li><li><p>filtering invalid observations.</p></li></ul><hr><h2>22.2 Outlier Processing</h2><pre><code class="language-python">handle_outliers()
outlier_tables()
</code></pre><p>Responsible for:</p><ul><li><p>robust outlier detection;</p></li><li><p>treatment;</p></li><li><p>outlier reporting.</p></li></ul><hr><h2>22.3 Station Statistics</h2><pre><code class="language-python">station_summary()
</code></pre><p>Produces station-level descriptive statistics.</p><hr><h2>22.4 Time-Series Construction</h2><pre><code class="language-python">build_series()
season_of()
climatology()
anomalies()
build_panel()
</code></pre><p>Responsible for constructing the forecasting-ready temporal dataset.</p><hr><h2>22.5 Backtesting</h2><pre><code class="language-python">run_backtest()
</code></pre><p>Performs rolling-origin historical forecasting experiments.</p><hr><h2>22.6 Model Evaluation</h2><pre><code class="language-python">metric_row()
metrics_by()
exceed_by()
pick_primary()
attach_intervals()
</code></pre><p>Responsible for:</p><ul><li><p>forecast metrics;</p></li><li><p>threshold metrics;</p></li><li><p>model comparison;</p></li><li><p>primary-model selection;</p></li><li><p>prediction intervals.</p></li></ul><hr><h2>22.7 Future Forecasting</h2><pre><code class="language-python">final_forecast()
</code></pre><p>Generates future predictions using the selected forecasting framework.</p><hr><h2>22.8 Visualization</h2><p>The visualization layer contains functions such as:</p><pre><code class="language-python">fig_availability()
fig_river_profile()
fig_timeseries()
fig_seasonality()
fig_month_heat()
fig_acf_corr()
fig_distribution()
fig_metrics_horizon()
fig_scatter()
fig_heat()
fig_backtest_ts()
fig_error_box()
fig_season_error()
fig_exceed()
fig_coverage()
fig_forecast()
</code></pre><p>These functions produce the diagnostic and reporting figures used throughout the analysis.</p><hr><h2>22.9 Forecasting Orchestration</h2><pre><code class="language-python">run_module()
</code></pre><p>Coordinates the complete forecasting workflow for either monthly or quarterly analysis.</p><p>The main entry point is:</p><pre><code class="language-python">main()
</code></pre><p>which executes the overall pipeline and exports the resulting artifacts.</p><hr><h1>23. Reproducibility</h1><p>Reproducibility is a central design principle of the project.</p><p>The pipeline supports reproducibility through:</p><ul><li><p>deterministic preprocessing rules;</p></li><li><p>explicit configuration parameters;</p></li><li><p>fixed random seeds;</p></li><li><p>automated output generation;</p></li><li><p>cleaning logs;</p></li><li><p>saved evaluation tables;</p></li><li><p>diagnostic figures;</p></li><li><p>textual summaries.</p></li></ul><p>The HistGradientBoosting model uses:</p><pre><code class="language-python">random_state=0
</code></pre><p>to reduce variation between repeated executions under the same computational environment.</p><p>The generated <code inline="">summary.txt</code>, <code inline="">run.log</code>, Excel workbook, tables, and figures provide an auditable record of the forecasting process.</p><hr><h1>24. Limitations and Methodological Considerations</h1><h2>24.1 Dependence on Historical Conditions</h2><p>The models learn relationships from historical observations.</p><p>If future environmental conditions differ substantially from the historical period, forecasting performance may deteriorate.</p><p>This is a fundamental limitation of data-driven forecasting.</p><hr><h2>24.2 Sparse Observations</h2><p>Stations with limited historical observations provide less information for estimating temporal behavior.</p><p>The station freshness check reduces the risk of forecasting from outdated observations, but it cannot eliminate the underlying information limitation caused by sparse monitoring.</p><hr><h2>24.3 Genuine Extreme Events</h2><p>Winsorization limits the influence of extreme observations.</p><p>Although this can reduce the impact of potentially problematic measurements, it can also reduce the influence of genuine but rare pollution events.</p><p>Therefore, outlier treatment represents a methodological trade-off rather than a universally correct preprocessing decision.</p><hr><h2>24.4 Prediction Interval Assumptions</h2><p>Prediction intervals are calibrated using historical forecast errors.</p><p>Consequently, their reliability depends on the assumption that future error behavior remains reasonably comparable to historical error behavior.</p><p>Abrupt environmental regime changes may violate this assumption.</p><hr><h2>24.5 Threshold Dependence</h2><p>Threshold classification metrics depend directly on the selected threshold.</p><p>The current implementation uses:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>0.5</mn><mtext>  </mtext><mi>m</mi><mi>g</mi><mi mathvariant="normal">/</mi><mi>d</mi><msup><mi>m</mi><mn>3</mn></msup></mrow><annotation encoding="application/x-tex">0.5\;mg/dm^3</annotation></semantics></math></span><p>Changing the threshold changes:</p><ul><li><p>the number of exceedances;</p></li><li><p>class balance;</p></li><li><p>precision;</p></li><li><p>recall;</p></li><li><p>F1-score.</p></li></ul><p>Threshold results should therefore always be interpreted together with the threshold definition.</p><hr><h1>25. Recommended Result Interpretation</h1><p>The output should be interpreted in a structured sequence.</p><h2>Step 1 — Validate Data Quality</h2><p>Review:</p><pre><code class="language-text">01_cleaning_log
02_outliers_by_station
03_station_summary
</code></pre><p>before interpreting model performance.</p><hr><h2>Step 2 — Understand Temporal Structure</h2><p>Inspect:</p><pre><code class="language-text">availability
time series
seasonality
ACF
cross-station correlation
</code></pre><p>These analyses provide context for the temporal and seasonal features used by the forecasting models.</p><hr><h2>Step 3 — Evaluate Forecasting Performance</h2><p>Review:</p><pre><code class="language-text">*_metrics_by_h
</code></pre><p>and compare the forecasting models with:</p><pre><code class="language-text">Ridge
HGB
Persistence
Climatology
</code></pre><p>The comparison should be performed across forecast horizons rather than relying on a single aggregated number.</p><hr><h2>Step 4 — Inspect Model Selection</h2><p>The primary model is selected according to the predefined mean-MAE criterion across evaluated horizons.</p><hr><h2>Step 5 — Evaluate Spatial Robustness</h2><p>Review:</p><pre><code class="language-text">*_metrics_station_h
*_heat_mae
*_heat_skill
*_heat_r2
</code></pre><p>This reveals whether model behavior is consistent across monitoring stations.</p><hr><h2>Step 6 — Evaluate Uncertainty</h2><p>Review:</p><pre><code class="language-text">*_coverage
</code></pre><p>and compare empirical interval coverage with nominal coverage.</p><hr><h2>Step 7 — Evaluate Threshold Detection</h2><p>Review:</p><pre><code class="language-text">*_exceed_by_h
*_exceed_station
</code></pre><p>with attention to:</p><ul><li><p>Precision;</p></li><li><p>Recall;</p></li><li><p>F1-score.</p></li></ul><hr><h2>Step 8 — Inspect Future Forecasts</h2><p>Finally, review:</p><pre><code class="language-text">*_forecast
</code></pre><p>together with the corresponding forecast figures.</p><p>The future forecast should always be interpreted together with its uncertainty intervals and historical model performance.</p><hr><h1>26. Technical Formulation</h1><p>Let the original NH4 concentration at time <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>t</mi></mrow><annotation encoding="application/x-tex">t</annotation></semantics></math></span> be:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>X</mi><mi>t</mi></msub><mo>=</mo><mi>N</mi><mi>H</mi><msub><mn>4</mn><mi>t</mi></msub></mrow><annotation encoding="application/x-tex">X_t = NH4_t</annotation></semantics></math></span><p>The transformed concentration is:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>L</mi><mi>t</mi></msub><mo>=</mo><mi>log</mi><mo>⁡</mo><mo stretchy="false">(</mo><mn>1</mn><mo>+</mo><msub><mi>X</mi><mi>t</mi></msub><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">L_t = \log(1+X_t)</annotation></semantics></math></span><p>Seasonal climatology is defined as:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>C</mi><mi>t</mi></msub><mo>=</mo><mi>E</mi><mo stretchy="false">[</mo><msub><mi>L</mi><mi>t</mi></msub><mo>∣</mo><mi>S</mi><mi>e</mi><mi>a</mi><mi>s</mi><mi>o</mi><msub><mi>n</mi><mi>t</mi></msub><mo stretchy="false">]</mo></mrow><annotation encoding="application/x-tex">C_t = E[L_t \mid Season_t]</annotation></semantics></math></span><p>The seasonal anomaly is:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>A</mi><mi>t</mi></msub><mo>=</mo><msub><mi>L</mi><mi>t</mi></msub><mo>−</mo><msub><mi>C</mi><mi>t</mi></msub></mrow><annotation encoding="application/x-tex">A_t = L_t-C_t</annotation></semantics></math></span><p>The feature vector can be represented as:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>F</mi><mi>t</mi></msub><mo>=</mo><mo stretchy="false">[</mo><msub><mi>A</mi><mi>t</mi></msub><mo separator="true">,</mo><msub><mi>A</mi><mrow><mi>t</mi><mo>−</mo><mn>1</mn></mrow></msub><mo separator="true">,</mo><msub><mi>A</mi><mrow><mi>t</mi><mo>−</mo><mn>2</mn></mrow></msub><mo separator="true">,</mo><mi>R</mi><mi>o</mi><mi>l</mi><mi>l</mi><mi>i</mi><mi>n</mi><mi>g</mi><mi>M</mi><mi>e</mi><mi>a</mi><msub><mi>n</mi><mi>t</mi></msub><mo separator="true">,</mo><mi>S</mi><mi>e</mi><mi>a</mi><mi>s</mi><mi>o</mi><msub><mi>n</mi><mi>t</mi></msub><mo separator="true">,</mo><mi>D</mi><mi>i</mi><mi>s</mi><mi>t</mi><mi>a</mi><mi>n</mi><mi>c</mi><mi>e</mi><mo separator="true">,</mo><mi>P</mi><mi>e</mi><mi>r</mi><mi>s</mi><mi>i</mi><mi>s</mi><mi>t</mi><mi>e</mi><mi>n</mi><mi>c</mi><mi>e</mi><mo separator="true">,</mo><mi>S</mi><mi>e</mi><mi>a</mi><mi>s</mi><mi>o</mi><mi>n</mi><mi>a</mi><mi>l</mi><mi>N</mi><mi>a</mi><mi>i</mi><mi>v</mi><mi>e</mi><mo separator="true">,</mo><mo>…</mo><mo stretchy="false">]</mo></mrow><annotation encoding="application/x-tex">F_t = [ A_t, A_{t-1}, A_{t-2}, RollingMean_t, Season_t, Distance, Persistence, SeasonalNaive, \ldots ]</annotation></semantics></math></span><p>The forecasting problem is then:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mover accent="true"><mi>A</mi><mo>^</mo></mover><mrow><mi>t</mi><mo>+</mo><mi>h</mi></mrow></msub><mo>=</mo><mi>f</mi><mo stretchy="false">(</mo><msub><mi>F</mi><mi>t</mi></msub><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\hat{A}_{t+h}=f(F_t)</annotation></semantics></math></span><p>where <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>f</mi></mrow><annotation encoding="application/x-tex">f</annotation></semantics></math></span> represents either:</p><ul><li><p>Ridge Regression;</p></li><li><p>HistGradientBoosting.</p></li></ul><p>The predicted log concentration is reconstructed as:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mover accent="true"><mi>L</mi><mo>^</mo></mover><mrow><mi>t</mi><mo>+</mo><mi>h</mi></mrow></msub><mo>=</mo><msub><mi>C</mi><mrow><mi>t</mi><mo>+</mo><mi>h</mi></mrow></msub><mo>+</mo><msub><mover accent="true"><mi>A</mi><mo>^</mo></mover><mrow><mi>t</mi><mo>+</mo><mi>h</mi></mrow></msub></mrow><annotation encoding="application/x-tex">\hat{L}_{t+h} = C_{t+h}+\hat{A}_{t+h}</annotation></semantics></math></span><p>Finally, the forecast is transformed back to the original concentration scale:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mover accent="true"><mrow><mi>N</mi><mi>H</mi><mn>4</mn></mrow><mo stretchy="true">^</mo></mover><mrow><mi>t</mi><mo>+</mo><mi>h</mi></mrow></msub><mo>=</mo><msup><mi>e</mi><msub><mover accent="true"><mi>L</mi><mo>^</mo></mover><mrow><mi>t</mi><mo>+</mo><mi>h</mi></mrow></msub></msup><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">\widehat{NH4}_{t+h} = e^{\hat{L}_{t+h}}-1</annotation></semantics></math></span><p>Historical out-of-sample residuals are then used to estimate empirical prediction intervals around the forecast.</p><hr><h1>27. Project Strengths</h1><p>The methodology provides several important strengths.</p><h3>Time-Aware Validation</h3><p>Historical forecasting situations are simulated through rolling-origin backtesting instead of random cross-validation.</p><h3>Explicit Baselines</h3><p>Machine-learning models are evaluated alongside persistence and climatology baselines.</p><h3>Robust Data Processing</h3><p>Potentially extreme observations are handled using explicit statistical procedures rather than being automatically discarded.</p><h3>Seasonal Representation</h3><p>Seasonality is explicitly incorporated through climatology and anomaly features.</p><h3>Multiple Forecast Horizons</h3><p>Model behavior is evaluated at multiple lead times.</p><h3>Spatial Information</h3><p>Station distance is incorporated as a predictive variable.</p><h3>Uncertainty Quantification</h3><p>The system produces both point forecasts and empirical prediction intervals.</p><h3>Threshold Analysis</h3><p>The framework evaluates both continuous forecasting accuracy and threshold exceedance detection.</p><h3>Automated Reporting</h3><p>Figures, tables, Excel workbooks, logs, summaries, and forecast outputs are generated automatically.</p><h3>Reproducible Workflow</h3><p>The complete process can be rerun using explicit preprocessing, modelling, evaluation, and output-generation procedures.</p><hr><h1>28. Potential Future Improvements</h1><p>The current framework provides a strong foundation for future development.</p><h2>28.1 Additional Machine-Learning Models</h2><p>Future versions could evaluate:</p><ul><li><p>Random Forest;</p></li><li><p>XGBoost;</p></li><li><p>LightGBM;</p></li><li><p>CatBoost;</p></li><li><p>quantile regression approaches;</p></li><li><p>temporal neural networks;</p></li><li><p>specialized statistical time-series models.</p></li></ul><p>Any additional model should be evaluated under the same rolling-origin framework to maintain methodological comparability.</p><hr><h2>28.2 Time-Aware Hyperparameter Optimization</h2><p>The current Ridge and HistGradientBoosting configurations are manually specified.</p><p>Future versions could introduce hyperparameter optimization while ensuring that only historical training information is used within each validation window.</p><p>This prevents future information from entering the tuning process.</p><hr><h2>28.3 Improved Spatial Modelling</h2><p>The current spatial representation primarily uses station distance.</p><p>Additional spatial features could include:</p><ul><li><p>upstream/downstream relationships;</p></li><li><p>neighboring station concentrations;</p></li><li><p>river segments;</p></li><li><p>catchment characteristics;</p></li><li><p>land-use variables.</p></li></ul><p>These variables could provide a more explicit representation of spatial dependence.</p><hr><h2>28.4 Hydrological and Environmental Variables</h2><p>Additional environmental predictors could include:</p><ul><li><p>rainfall;</p></li><li><p>river discharge;</p></li><li><p>water temperature;</p></li><li><p>flow velocity;</p></li><li><p>dissolved oxygen;</p></li><li><p>conductivity;</p></li><li><p>pH;</p></li><li><p>wastewater discharge indicators.</p></li></ul><p>Such variables may help explain short-term NH4 variations that historical NH4 values alone cannot fully capture.</p><hr><h2>28.5 Advanced Uncertainty Modelling</h2><p>Future versions could investigate:</p><ul><li><p>quantile regression;</p></li><li><p>conformal prediction;</p></li><li><p>quantile gradient boosting;</p></li><li><p>probabilistic forecasting;</p></li><li><p>Bayesian models.</p></li></ul><p>These approaches could provide more flexible representations of predictive uncertainty.</p><hr><h1>29. Conclusion</h1><p><strong>Spatiotemporal Forecasting of River Ammonium Concentrations</strong> implements a complete data-driven framework for environmental water-quality forecasting.</p><p>Rather than treating machine learning as an isolated modelling step, the project integrates:</p><pre><code class="language-text">Data Quality
      ↓
Environmental Anomaly Detection
      ↓
Exploratory Analysis
      ↓
Temporal Aggregation
      ↓
Seasonal Modelling
      ↓
Feature Engineering
      ↓
Machine Learning
      ↓
Time-Aware Backtesting
      ↓
Model Comparison
      ↓
Uncertainty Estimation
      ↓
Threshold Analysis
      ↓
Future Forecasting
</code></pre><p>The central methodological principle is:</p><blockquote><p><strong>Forecast quality should be demonstrated through realistic out-of-sample evaluation rather than assumed from model complexity.</strong></p></blockquote><p>Ridge Regression provides a regularized linear modelling framework, while HistGradientBoosting provides a nonlinear tree-based alternative. Both are evaluated under the same temporal backtesting procedure, allowing model performance to be assessed empirically.</p><p>The final system goes beyond producing a single point prediction. It provides:</p><ul><li><p>point forecasts;</p></li><li><p>prediction intervals;</p></li><li><p>threshold exceedance analysis;</p></li><li><p>baseline comparisons;</p></li><li><p>station-level diagnostics;</p></li><li><p>horizon-specific evaluation;</p></li><li><p>seasonal performance analysis;</p></li><li><p>automated figures and tables;</p></li><li><p>Excel-based numerical results;</p></li><li><p>execution logs;</p></li><li><p>and reproducible forecasting outputs.</p></li></ul><p>The resulting framework provides a structured foundation for <strong>river water-quality analysis, NH4 concentration forecasting, environmental monitoring, anomaly assessment, and reproducible machine-learning research</strong>.</p></body></html><!--EndFragment-->
</body>
</html># Spatiotemporal Forecasting of River Ammonium Concentrations

> An end-to-end statistical and machine-learning framework for analyzing, validating, and forecasting ammonium (NH4) concentrations in river water.

---

## Table of Contents

1. [[Project Overview](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#1-project-overview)](#1-project-overview)
2. [[Research Motivation](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#2-research-motivation)](#2-research-motivation)
3. [[Project Objectives](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#3-project-objectives)](#3-project-objectives)
4. [[Methodological Framework](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#4-methodological-framework)](#4-methodological-framework)
5. [[Dataset Structure](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#5-dataset-structure)](#5-dataset-structure)
6. [[Data Validation and Quality Control](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#6-data-validation-and-quality-control)](#6-data-validation-and-quality-control)
7. [[Outlier Detection and Treatment](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#7-outlier-detection-and-treatment)](#7-outlier-detection-and-treatment)
8. [[Exploratory Data Analysis](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#8-exploratory-data-analysis)](#8-exploratory-data-analysis)
9. [[Temporal Aggregation and Time-Series Construction](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#9-temporal-aggregation-and-time-series-construction)](#9-temporal-aggregation-and-time-series-construction)
10. [[Feature Engineering](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#10-feature-engineering)](#10-feature-engineering)
11. [[Forecasting Models](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#11-forecasting-models)](#11-forecasting-models)
12. [[Time-Aware Backtesting](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#12-time-aware-backtesting)](#12-time-aware-backtesting)
13. [[Model Evaluation and Selection](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#13-model-evaluation-and-selection)](#13-model-evaluation-and-selection)
14. [[Uncertainty Quantification](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#14-uncertainty-quantification)](#14-uncertainty-quantification)
15. [[Threshold Exceedance Analysis](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#15-threshold-exceedance-analysis)](#15-threshold-exceedance-analysis)
16. [[Station Freshness and Forecast Eligibility](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#16-station-freshness-and-forecast-eligibility)](#16-station-freshness-and-forecast-eligibility)
17. [[Monthly and Quarterly Forecasting](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#17-monthly-and-quarterly-forecasting)](#17-monthly-and-quarterly-forecasting)
18. [[Diagnostic Visualization](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#18-diagnostic-visualization)](#18-diagnostic-visualization)
19. [[Future Forecasting](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#19-future-forecasting)](#19-future-forecasting)
20. [[Output Structure](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#20-output-structure)](#20-output-structure)
21. [[Excel Results Workbook](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#21-excel-results-workbook)](#21-excel-results-workbook)
22. [[Software Architecture](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#22-software-architecture)](#22-software-architecture)
23. [[Reproducibility](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#23-reproducibility)](#23-reproducibility)
24. [[Limitations and Methodological Considerations](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#24-limitations-and-methodological-considerations)](#24-limitations-and-methodological-considerations)
25. [[Recommended Result Interpretation](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#25-recommended-result-interpretation)](#25-recommended-result-interpretation)
26. [[Technical Formulation](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#26-technical-formulation)](#26-technical-formulation)
27. [[Project Strengths](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#27-project-strengths)](#27-project-strengths)
28. [[Potential Future Improvements](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#28-potential-future-improvements)](#28-potential-future-improvements)
29. [[Conclusion](https://chatgpt.com/c/6ab5579d-0990-83ec-a6c7-072720b02040#29-conclusion)](#29-conclusion)

---

# 1. Project Overview

**Spatiotemporal Forecasting of River Ammonium Concentrations** is an end-to-end statistical and machine-learning framework for analyzing and forecasting ammonium (NH4) concentrations in river water using historical environmental monitoring data.

The project addresses a practical problem in environmental data science: water-quality observations are rarely collected as a perfectly regular time series. Monitoring stations may have different sampling frequencies, irregular observation dates, missing values, extreme measurements, and substantial seasonal variation.

Instead of treating forecasting as a single machine-learning task, this project implements a complete analytical pipeline:

```text
Raw Monitoring Data
        │
        ▼
Data Validation & Quality Control
        │
        ▼
Outlier Detection & Treatment
        │
        ▼
Station-Level Exploratory Analysis
        │
        ▼
Temporal Aggregation
        │
        ▼
Log Transformation
        │
        ▼
Seasonality & Climatology
        │
        ▼
Feature Engineering
        │
        ▼
Forecasting Models
        │
        ▼
Rolling-Origin Backtesting
        │
        ▼
Model Evaluation
        │
        ▼
Primary Model Selection
        │
        ├───────────────┐
        ▼               ▼
Prediction         Threshold
Intervals          Analysis
        │               │
        └───────┬───────┘
                ▼
        Future Forecasts
```

Two supervised-learning approaches are evaluated:

* **Ridge Regression**
* **HistGradientBoostingRegressor**

The models are evaluated using historical out-of-sample forecasting experiments rather than random train-test splitting. This preserves the temporal structure of the environmental data and provides a more realistic estimate of future forecasting performance.

The framework supports both **monthly** and **quarterly** forecasting.

---

# 2. Research Motivation

## 2.1 Environmental monitoring is inherently spatiotemporal

River water quality varies across both **time** and **location**.

Each monitoring station represents a specific spatial position along the river, while repeated measurements at that station describe how water quality changes over time.

Consequently, NH4 forecasting must account for several interacting characteristics:

* temporal dependence;
* seasonal variation;
* spatial differences between stations;
* irregular sampling;
* missing observations;
* extreme concentrations;
* changes in monitoring frequency.

A forecasting system that ignores these properties may produce artificially optimistic evaluation results or forecasts that are difficult to interpret operationally.

## 2.2 Challenges in environmental observations

Real-world monitoring datasets may contain:

* missing values;
* irregular sampling intervals;
* duplicated records;
* invalid dates;
* non-numeric measurements;
* zero concentrations;
* extreme observations;
* stations with different monitoring frequencies;
* seasonal effects;
* temporal autocorrelation;
* spatial relationships between stations.

An important methodological consideration is that an extreme observation should **not automatically be interpreted as an error**.

A high NH4 concentration may represent:

* a genuine pollution event;
* episodic discharge;
* unusual hydrological conditions;
* or an actual environmental anomaly.

Therefore, the pipeline emphasizes **robust detection and controlled treatment of extreme observations rather than indiscriminate deletion**.

---

# 3. Project Objectives

The project is designed around seven primary objectives.

## 3.1 Data Quality Control

Identify invalid or unusable observations while preserving potentially meaningful environmental extremes.

## 3.2 NH4 Dynamics Analysis

Characterize:

* concentration distributions;
* temporal patterns;
* seasonality;
* autocorrelation;
* station-level differences;
* and cross-station relationships.

## 3.3 Forecasting Dataset Construction

Transform irregular environmental observations into structured monthly and quarterly time series suitable for supervised forecasting.

## 3.4 Model Comparison

Compare Ridge Regression and HistGradientBoosting under the same forecasting and validation framework.

## 3.5 Forecast Uncertainty Quantification

Construct empirical prediction intervals representing uncertainty around future point forecasts.

The implementation produces:

* 80% prediction intervals;
* 95% prediction intervals.

## 3.6 Threshold Exceedance Detection

Evaluate the ability of the forecasting system to identify NH4 concentrations exceeding the predefined threshold:

$$
0.5\;mg/dm^3
$$

The analysis includes classification metrics such as:

* Precision;
* Recall;
* F1-score.

## 3.7 Operational Forecasting

Generate future NH4 forecasts for stations that contain sufficiently recent observations and satisfy the forecasting eligibility criteria.

---

# 4. Methodological Framework

The complete methodology consists of several sequential stages.

### Stage 1 — Data Validation

Raw observations are inspected for structural and numerical validity.

### Stage 2 — Robust Outlier Handling

Potentially abnormal measurements are identified and handled using robust statistical procedures.

### Stage 3 — Exploratory Data Analysis

The spatial, temporal, and statistical structure of NH4 is investigated.

### Stage 4 — Temporal Aggregation

Observations are transformed into regular monthly or quarterly time series.

### Stage 5 — Transformation

NH4 concentrations are transformed using:

$$
L_t = \log(1 + NH4_t)
$$

This transformation reduces the influence of strong right-skewness and allows zero concentrations to remain valid.

### Stage 6 — Seasonal Representation

Seasonal climatology and anomalies are constructed to separate recurring seasonal behavior from deviations from typical conditions.

### Stage 7 — Feature Engineering

Temporal, seasonal, spatial, persistence, and rolling-window features are constructed.

### Stage 8 — Model Training

Ridge Regression and HistGradientBoosting are trained using the forecasting feature set.

### Stage 9 — Rolling-Origin Backtesting

Historical forecasting situations are simulated to evaluate genuine out-of-sample performance.

### Stage 10 — Model Selection

The primary model is selected according to the predefined evaluation criterion based on mean MAE across forecast horizons.

### Stage 11 — Uncertainty Estimation

Historical out-of-sample forecast errors are used to construct empirical prediction intervals.

### Stage 12 — Threshold Analysis

Forecasts are evaluated in terms of their ability to identify concentrations above the predefined threshold.

### Stage 13 — Future Forecasting

The selected forecasting framework is applied to eligible stations to generate future predictions.

---

# 5. Dataset Structure

The forecasting pipeline requires at least four core variables.

| Column       | Description                       |
| ------------ | --------------------------------- |
| `ID_Station` | Monitoring station identifier     |
| `Date`       | Date of water-quality observation |
| `NH4`        | Measured ammonium concentration   |
| `Distance`   | Station distance along the river  |

The `Distance` variable provides a simple spatial representation of station position and can therefore be incorporated into the forecasting feature set.

---

# 6. Data Validation and Quality Control

Data quality control is performed before statistical analysis and model development.

The preprocessing stage is responsible for identifying observations that cannot be reliably used by subsequent analytical procedures.

Typical validation checks include:

* date validity;
* numeric conversion;
* missing values;
* duplicated observations;
* invalid measurements;
* station identification;
* temporal consistency;
* and basic structural integrity.

The objective is not to maximize the number of removed observations.

Instead, the objective is to establish a dataset in which:

> **observations used by the forecasting system satisfy explicit and reproducible validity criteria.**

Every important cleaning operation is recorded in the generated cleaning log, allowing preprocessing decisions to be reviewed after model execution.

---

# 7. Outlier Detection and Treatment

Environmental datasets frequently contain observations that are substantially different from the typical distribution.

The project therefore distinguishes between:

1. **statistical extremeness**, and
2. **data invalidity**.

These concepts should not be treated as equivalent.

An observation can be statistically extreme while still representing a genuine environmental event.

The pipeline therefore uses robust outlier detection and controlled treatment rather than automatically deleting all extreme values.

Winsorization is used where appropriate to limit the influence of extreme observations on model estimation.

This approach provides a compromise between:

* preserving environmental information;
* and preventing a small number of extreme observations from dominating the statistical model.

Outlier information is also retained in reporting tables so that the analyst can inspect the affected stations.

---

# 8. Exploratory Data Analysis

Exploratory analysis is performed before forecasting to understand the structure of the monitoring system.

## 8.1 Availability Analysis

The availability heatmap shows the distribution of observations across:

* stations;
* and time.

This helps identify:

* sparse stations;
* monitoring gaps;
* changes in sampling frequency;
* and periods with insufficient observations.

## 8.2 River Profile

The river profile visualizes station locations according to their distance along the river.

This provides spatial context for subsequent station-level analysis.

## 8.3 Distribution Analysis

NH4 distributions are examined to identify:

* skewness;
* concentration ranges;
* extreme observations;
* and differences between stations.

## 8.4 Temporal Analysis

Monthly time-series plots are used to examine:

* long-term trends;
* temporal variability;
* anomalous periods;
* and possible structural changes.

## 8.5 Seasonal Analysis

Seasonal boxplots and month-level summaries reveal recurring annual patterns.

## 8.6 Autocorrelation

Autocorrelation analysis examines whether current NH4 concentrations are related to previous observations.

This provides empirical motivation for lag-based forecasting features.

## 8.7 Cross-Station Correlation

Cross-station correlation analysis investigates whether monitoring stations exhibit related concentration patterns.

Such relationships can provide evidence for spatial dependence within the river system.

---

# 9. Temporal Aggregation and Time-Series Construction

Raw monitoring data may contain observations at irregular dates.

Machine-learning forecasting requires a structured temporal representation.

The pipeline therefore aggregates observations into two possible temporal resolutions:

* **monthly**;
* **quarterly**.

The choice of resolution depends on the availability and density of monitoring observations.

The resulting time series provide a common temporal structure for:

* feature generation;
* model training;
* backtesting;
* and future forecasting.

---

# 10. Feature Engineering

Feature engineering converts the historical monitoring record into predictive information.

## 10.1 Log Transformation

The concentration is transformed as:

$$
L_t = \log(1 + X_t)
$$

where:

$$
X_t = NH4_t
$$

The inverse transformation is:

$$
\widehat{NH4}_{t+h}
=
e^{\widehat{L}_{t+h}} - 1
$$

---

## 10.2 Seasonal Climatology

A seasonal climatology represents the typical transformed concentration associated with a given season.

$$
C_t = E[L_t \mid Season_t]
$$

This provides a baseline representation of expected seasonal behavior.

---

## 10.3 Seasonal Anomaly

The anomaly is defined as:

$$
A_t = L_t - C_t
$$

The anomaly therefore measures how far the current transformed concentration deviates from its typical seasonal level.

---

## 10.4 Lag Features

Historical anomalies are included as predictive variables:

$$
A_{t-1}, A_{t-2}, \ldots
$$

These variables allow the model to capture temporal dependence.

---

## 10.5 Rolling Features

Rolling statistics summarize recent historical behavior.

Examples include:

* rolling mean;
* rolling variability;
* recent concentration behavior.

Rolling features help represent local temporal conditions rather than relying exclusively on individual lag observations.

---

## 10.6 Seasonal Features

Season information allows the model to distinguish between different parts of the annual cycle.

---

## 10.7 Spatial Features

`Distance` provides a spatial representation of station location along the river.

This allows the model to incorporate spatial variation between monitoring locations.

---

## 10.8 Baseline Features

The forecasting framework also incorporates baseline concepts such as:

* persistence;
* seasonal naive forecasting;
* climatology.

These baselines are important because machine-learning performance should be interpreted relative to simple forecasting strategies.

---

# 11. Forecasting Models

Two primary supervised-learning models are evaluated.

## 11.1 Ridge Regression

Ridge Regression is a regularized linear regression model.

Conceptually, it estimates:

$$
\hat{y} = \beta_0 + \beta_1X_1 + \cdots + \beta_pX_p
$$

while applying L2 regularization to the coefficients.

Its main characteristics are:

* linear relationships;
* coefficient regularization;
* relatively stable estimation;
* low model complexity;
* strong interpretability compared with nonlinear tree models.

Ridge provides an important linear benchmark for the forecasting problem.

---

## 11.2 HistGradientBoosting

`HistGradientBoostingRegressor` is a histogram-based gradient boosting model based on decision trees.

Unlike Ridge Regression, it can model nonlinear relationships and interactions between features.

This makes it suitable for situations where:

* lag effects are nonlinear;
* seasonal effects interact with other variables;
* spatial and temporal features interact;
* relationships cannot be adequately represented by a linear function.

The model uses:

```python
random_state=0
```

to improve reproducibility between repeated executions under the same computational environment.

---

## 11.3 Why Compare Two Model Families?

The objective is not to assume that a more complex model must outperform a simpler model.

Instead, the project compares:

```text
Ridge Regression
      │
      │ Linear relationship
      │ Regularization
      ▼
Historical features

versus

HistGradientBoosting
      │
      │ Nonlinear relationships
      │ Feature interactions
      ▼
Historical features
```

Both models are evaluated using the same historical backtesting framework.

Model selection is therefore based on empirical forecasting performance rather than model complexity.

---

# 12. Time-Aware Backtesting

## 12.1 Why Random Train-Test Splitting Is Inappropriate

A random split can mix observations from different points in time.

For example:

```text
Historical Data
──────────────────────────────────────► Time

Training:   ███ ███ ███ ███
Testing:       ███ ███
```

This can allow information from later periods to influence model training.

Such leakage can result in overly optimistic performance estimates.

---

## 12.2 Rolling-Origin Evaluation

The project therefore uses rolling-origin backtesting.

Conceptually:

```text
Fold 1

TRAIN ───────────────► TEST
████████████████████   ███


Fold 2

TRAIN ───────────────────► TEST
███████████████████████    ███


Fold 3

TRAIN ───────────────────────► TEST
███████████████████████████    ███
```

At every evaluation point:

1. only historical observations available at that time are used for training;
2. the model predicts a future period;
3. the prediction is compared with the actual observation;
4. the forecasting origin moves forward;
5. the process is repeated.

This reproduces the conditions of real forecasting more closely than random cross-validation.

---

# 13. Model Evaluation and Selection

The forecasting system evaluates multiple dimensions of predictive performance.

## 13.1 Mean Absolute Error

$$
MAE =
\frac{1}{n}
\sum_{i=1}^{n}
|y_i-\hat{y}_i|
$$

MAE measures the average absolute difference between predictions and observations.

---

## 13.2 Root Mean Squared Error

$$
RMSE =
\sqrt{
\frac{1}{n}
\sum_{i=1}^{n}
(y_i-\hat{y}_i)^2
}
$$

RMSE gives greater weight to large prediction errors.

---

## 13.3 Coefficient of Determination

$$
R^2 =
1-
\frac{
\sum_i(y_i-\hat{y}_i)^2
}{
\sum_i(y_i-\bar{y})^2
}
$$

R² provides information about the proportion of observed variance explained by the predictions under the evaluation setting.

---

## 13.4 Bias

Prediction error is defined as:

$$
Error = Prediction - Observation
$$

The sign of the error provides information about systematic:

* overprediction;
* underprediction.

---

## 13.5 Forecast Horizon

Performance is evaluated separately by forecast horizon.

This is important because a model can behave differently when forecasting:

* one period ahead;
* several periods ahead;
* or further into the future.

---

## 13.6 Station-Level Performance

Metrics are also examined by monitoring station.

This allows the analysis to identify whether forecasting performance varies substantially across spatial locations.

---

## 13.7 Seasonal Performance

Performance is evaluated by season to determine whether model accuracy changes during different parts of the annual cycle.

---

## 13.8 Primary Model Selection

The primary forecasting model is selected using the predefined criterion:

> **lowest mean MAE across the evaluated forecast horizons.**

The model is therefore selected based on out-of-sample evidence rather than being predetermined.

---

# 14. Uncertainty Quantification

A point forecast alone does not fully describe forecasting uncertainty.

The project therefore produces empirical prediction intervals using historical out-of-sample forecast errors.

The system generates:

* **80% prediction intervals**;
* **95% prediction intervals**.

The interval estimation procedure is based on the empirical distribution of historical forecast residuals.

This approach provides a practical estimate of forecast uncertainty without requiring a fully probabilistic forecasting model.

---

## 14.1 Interval Coverage

Empirical interval coverage is compared against nominal coverage.

For example:

* an 80% interval is expected to contain approximately 80% of relevant observations under stable conditions;
* a 95% interval is expected to contain approximately 95%.

The comparison helps identify whether the intervals are:

* too narrow;
* too wide;
* or reasonably calibrated.

---

# 15. Threshold Exceedance Analysis

In addition to continuous prediction accuracy, the project evaluates whether forecasts can identify potentially important concentration exceedances.

The current threshold is:

$$
NH4 > 0.5\;mg/dm^3
$$

Forecasts are converted into binary exceedance/non-exceedance outcomes.

The classification performance is evaluated using:

### Precision

$$
Precision =
\frac{TP}{TP+FP}
$$

### Recall

$$
Recall =
\frac{TP}{TP+FN}
$$

### F1-score

$$
F1 =
2
\frac{Precision \times Recall}
{Precision + Recall}
$$

These metrics describe different aspects of threshold detection and should therefore be interpreted together.

Changing the threshold will change the resulting classification performance.

---

# 16. Station Freshness and Forecast Eligibility

A forecasting model can produce technically valid predictions from historical data that are no longer representative of the current monitoring situation.

To reduce this risk, the pipeline checks the most recent observation date for every station.

Conceptually:

```text
Latest station observation
            │
            ▼
Compare with reference date
            │
      ┌─────┴─────┐
      ▼           ▼
   Recent       Too old
      │           │
      ▼           ▼
 Forecast      Exclude
```

Stations whose latest observations are too old relative to the common reference date are excluded from future forecasting.

The excluded station and its latest observation date are recorded in the summary output.

This provides a practical safeguard against producing forecasts from stale monitoring information.

---

# 17. Monthly and Quarterly Forecasting

The pipeline supports two temporal resolutions.

## 17.1 Monthly Forecasting

The monthly module uses:

```python
MONTHLY_STATIONS
MONTHLY
```

and produces monthly NH4 forecasts.

Monthly forecasting provides finer temporal resolution and can preserve more short-term temporal information when observations are sufficiently dense.

---

## 17.2 Quarterly Forecasting

The quarterly module uses:

```python
QUARTERLY_STATIONS
QUARTERLY
```

and produces quarterly forecasts.

Quarterly aggregation can be useful when:

* monitoring is sparse;
* monthly series contain excessive missingness;
* or a lower temporal resolution better represents the available observations.

---

## 17.3 Why Maintain Two Temporal Resolutions?

Monitoring stations do not necessarily have identical sampling frequencies.

Using a single temporal resolution for all stations can introduce unnecessary missingness or discard useful information.

The project therefore maintains separate monthly and quarterly forecasting modules.

This design allows the forecasting framework to adapt to the temporal density of the monitoring network.

---

# 18. Diagnostic Visualization

The pipeline automatically generates a collection of diagnostic figures.

## 18.1 Metrics vs Horizon

Displays:

* MAE;
* RMSE;
* R²;

as a function of forecast horizon.

This reveals how predictive performance changes as the forecast moves further into the future.

---

## 18.2 Observed vs Predicted

A scatter plot compares observed and predicted concentrations.

The ideal relationship is:

$$
Prediction = Observation
$$

Points close to the diagonal indicate smaller prediction errors.

---

## 18.3 Station × Horizon Heatmap

Shows model performance across:

* monitoring stations;
* forecast horizons.

This helps identify spatial and horizon-specific differences in performance.

---

## 18.4 Error Distribution

The error distribution is defined as:

$$
Error = Prediction - Observation
$$

The resulting boxplots can reveal:

* systematic bias;
* outliers;
* changing error variability;
* differences between forecast horizons.

---

## 18.5 Seasonal Error

MAE is calculated separately by target season.

This helps determine whether the forecasting system behaves differently during different parts of the annual cycle.

---

## 18.6 Future Forecast Visualization

The final forecast figure combines:

* recent observations;
* point forecasts;
* seasonal climatology;
* 80% prediction intervals;
* 95% prediction intervals;
* the NH4 threshold.

This provides a compact visual representation of both expected future concentration and forecast uncertainty.

---

# 19. Future Forecasting

After model evaluation and primary-model selection, the forecasting pipeline generates future NH4 predictions for eligible monitoring stations.

The forecast process incorporates:

1. the most recent available observations;
2. historical temporal features;
3. seasonal information;
4. spatial information;
5. the selected forecasting model;
6. empirical uncertainty estimates.

The output is therefore not limited to a single predicted concentration.

It provides a structured forecast containing:

* future point estimates;
* prediction intervals;
* threshold information;
* station identifiers;
* forecast horizons.

---

# 20. Output Structure

The pipeline automatically generates an output directory:

```text
outputs_nh4/
│
├── figures/
│   ├── 01_availability_heatmap.png
│   ├── 02_river_profile.png
│   ├── 03_distribution.png
│   ├── 04_timeseries_monthly.png
│   ├── 05_seasonality_boxplots.png
│   ├── 06_month_heatmap.png
│   ├── 07_acf.png
│   ├── 08_corr_heatmap.png
│   ├── monthly_metrics_vs_horizon.png
│   ├── monthly_scatter_obs_pred.png
│   ├── monthly_heat_mae.png
│   ├── monthly_heat_skill.png
│   ├── monthly_heat_r2.png
│   ├── monthly_backtest_timeseries.png
│   ├── monthly_error_by_horizon.png
│   ├── monthly_error_by_season.png
│   ├── monthly_exceed_metrics.png
│   ├── monthly_interval_coverage.png
│   ├── monthly_forecast.png
│   └── ...
│
├── tables/
│   ├── 01_cleaning_log.png
│   ├── 02_outliers_by_station.png
│   ├── 02_outliers_top40.png
│   ├── 03_station_summary.png
│   ├── monthly_metrics_by_horizon.png
│   ├── monthly_primary_station_h.png
│   ├── monthly_exceedance.png
│   ├── monthly_interval_coverage.png
│   ├── monthly_forecast_table.png
│   └── ...
│
├── nh4_results.xlsx
├── summary.txt
└── run.log
```

The output design separates:

* visualization;
* tabular results;
* numerical model outputs;
* execution logs;
* textual summaries.

This makes the pipeline easier to inspect, archive, and reproduce.

---

# 21. Excel Results Workbook

The generated Excel workbook contains detailed numerical results from the analysis.

Important preprocessing tables include:

```text
01_cleaning_log
02_outliers_list
02_outliers_by_station
03_station_summary
04_month_means
04_corr_anomalies
```

Monthly forecasting outputs include:

```text
monthly_backtest_preds
monthly_metrics_by_h
monthly_metrics_station_h
monthly_metrics_station
monthly_metrics_year
monthly_metrics_season
monthly_exceed_by_h
monthly_exceed_station
monthly_coverage
monthly_summary_by_h
monthly_forecast
```

Equivalent quarterly outputs are also generated.

The workbook therefore acts as the primary numerical record of the forecasting experiment.

---

# 22. Software Architecture

The codebase is organized into functional modules.

## 22.1 Data Loading

```python
load_and_filter()
```

Responsible for:

* loading data;
* validating input;
* filtering invalid observations.

---

## 22.2 Outlier Processing

```python
handle_outliers()
outlier_tables()
```

Responsible for:

* robust outlier detection;
* treatment;
* outlier reporting.

---

## 22.3 Station Statistics

```python
station_summary()
```

Produces station-level descriptive statistics.

---

## 22.4 Time-Series Construction

```python
build_series()
season_of()
climatology()
anomalies()
build_panel()
```

Responsible for constructing the forecasting-ready temporal dataset.

---

## 22.5 Backtesting

```python
run_backtest()
```

Performs rolling-origin historical forecasting experiments.

---

## 22.6 Model Evaluation

```python
metric_row()
metrics_by()
exceed_by()
pick_primary()
attach_intervals()
```

Responsible for:

* forecast metrics;
* threshold metrics;
* model comparison;
* primary-model selection;
* prediction intervals.

---

## 22.7 Future Forecasting

```python
final_forecast()
```

Generates future predictions using the selected forecasting framework.

---

## 22.8 Visualization

The visualization layer contains functions such as:

```python
fig_availability()
fig_river_profile()
fig_timeseries()
fig_seasonality()
fig_month_heat()
fig_acf_corr()
fig_distribution()
fig_metrics_horizon()
fig_scatter()
fig_heat()
fig_backtest_ts()
fig_error_box()
fig_season_error()
fig_exceed()
fig_coverage()
fig_forecast()
```

These functions produce the diagnostic and reporting figures used throughout the analysis.

---

## 22.9 Forecasting Orchestration

```python
run_module()
```

Coordinates the complete forecasting workflow for either monthly or quarterly analysis.

The main entry point is:

```python
main()
```

which executes the overall pipeline and exports the resulting artifacts.

---

# 23. Reproducibility

Reproducibility is a central design principle of the project.

The pipeline supports reproducibility through:

* deterministic preprocessing rules;
* explicit configuration parameters;
* fixed random seeds;
* automated output generation;
* cleaning logs;
* saved evaluation tables;
* diagnostic figures;
* textual summaries.

The HistGradientBoosting model uses:

```python
random_state=0
```

to reduce variation between repeated executions under the same computational environment.

The generated `summary.txt`, `run.log`, Excel workbook, tables, and figures provide an auditable record of the forecasting process.

---

# 24. Limitations and Methodological Considerations

## 24.1 Dependence on Historical Conditions

The models learn relationships from historical observations.

If future environmental conditions differ substantially from the historical period, forecasting performance may deteriorate.

This is a fundamental limitation of data-driven forecasting.

---

## 24.2 Sparse Observations

Stations with limited historical observations provide less information for estimating temporal behavior.

The station freshness check reduces the risk of forecasting from outdated observations, but it cannot eliminate the underlying information limitation caused by sparse monitoring.

---

## 24.3 Genuine Extreme Events

Winsorization limits the influence of extreme observations.

Although this can reduce the impact of potentially problematic measurements, it can also reduce the influence of genuine but rare pollution events.

Therefore, outlier treatment represents a methodological trade-off rather than a universally correct preprocessing decision.

---

## 24.4 Prediction Interval Assumptions

Prediction intervals are calibrated using historical forecast errors.

Consequently, their reliability depends on the assumption that future error behavior remains reasonably comparable to historical error behavior.

Abrupt environmental regime changes may violate this assumption.

---

## 24.5 Threshold Dependence

Threshold classification metrics depend directly on the selected threshold.

The current implementation uses:

$$
0.5\;mg/dm^3
$$

Changing the threshold changes:

* the number of exceedances;
* class balance;
* precision;
* recall;
* F1-score.

Threshold results should therefore always be interpreted together with the threshold definition.

---

# 25. Recommended Result Interpretation

The output should be interpreted in a structured sequence.

## Step 1 — Validate Data Quality

Review:

```text
01_cleaning_log
02_outliers_by_station
03_station_summary
```

before interpreting model performance.

---

## Step 2 — Understand Temporal Structure

Inspect:

```text
availability
time series
seasonality
ACF
cross-station correlation
```

These analyses provide context for the temporal and seasonal features used by the forecasting models.

---

## Step 3 — Evaluate Forecasting Performance

Review:

```text
*_metrics_by_h
```

and compare the forecasting models with:

```text
Ridge
HGB
Persistence
Climatology
```

The comparison should be performed across forecast horizons rather than relying on a single aggregated number.

---

## Step 4 — Inspect Model Selection

The primary model is selected according to the predefined mean-MAE criterion across evaluated horizons.

---

## Step 5 — Evaluate Spatial Robustness

Review:

```text
*_metrics_station_h
*_heat_mae
*_heat_skill
*_heat_r2
```

This reveals whether model behavior is consistent across monitoring stations.

---

## Step 6 — Evaluate Uncertainty

Review:

```text
*_coverage
```

and compare empirical interval coverage with nominal coverage.

---

## Step 7 — Evaluate Threshold Detection

Review:

```text
*_exceed_by_h
*_exceed_station
```

with attention to:

* Precision;
* Recall;
* F1-score.

---

## Step 8 — Inspect Future Forecasts

Finally, review:

```text
*_forecast
```

together with the corresponding forecast figures.

The future forecast should always be interpreted together with its uncertainty intervals and historical model performance.

---

# 26. Technical Formulation

Let the original NH4 concentration at time \(t\) be:

$$
X_t = NH4_t
$$

The transformed concentration is:

$$
L_t = \log(1+X_t)
$$

Seasonal climatology is defined as:

$$
C_t = E[L_t \mid Season_t]
$$

The seasonal anomaly is:

$$
A_t = L_t-C_t
$$

The feature vector can be represented as:

$$
F_t =
[
A_t,
A_{t-1},
A_{t-2},
RollingMean_t,
Season_t,
Distance,
Persistence,
SeasonalNaive,
\ldots
]
$$

The forecasting problem is then:

$$
\hat{A}_{t+h}=f(F_t)
$$

where \(f\) represents either:

* Ridge Regression;
* HistGradientBoosting.

The predicted log concentration is reconstructed as:

$$
\hat{L}_{t+h}
=
C_{t+h}+\hat{A}_{t+h}
$$

Finally, the forecast is transformed back to the original concentration scale:

$$
\widehat{NH4}_{t+h}
=
e^{\hat{L}_{t+h}}-1
$$

Historical out-of-sample residuals are then used to estimate empirical prediction intervals around the forecast.

---

# 27. Project Strengths

The methodology provides several important strengths.

### Time-Aware Validation

Historical forecasting situations are simulated through rolling-origin backtesting instead of random cross-validation.

### Explicit Baselines

Machine-learning models are evaluated alongside persistence and climatology baselines.

### Robust Data Processing

Potentially extreme observations are handled using explicit statistical procedures rather than being automatically discarded.

### Seasonal Representation

Seasonality is explicitly incorporated through climatology and anomaly features.

### Multiple Forecast Horizons

Model behavior is evaluated at multiple lead times.

### Spatial Information

Station distance is incorporated as a predictive variable.

### Uncertainty Quantification

The system produces both point forecasts and empirical prediction intervals.

### Threshold Analysis

The framework evaluates both continuous forecasting accuracy and threshold exceedance detection.

### Automated Reporting

Figures, tables, Excel workbooks, logs, summaries, and forecast outputs are generated automatically.

### Reproducible Workflow

The complete process can be rerun using explicit preprocessing, modelling, evaluation, and output-generation procedures.

---

# 28. Potential Future Improvements

The current framework provides a strong foundation for future development.

## 28.1 Additional Machine-Learning Models

Future versions could evaluate:

* Random Forest;
* XGBoost;
* LightGBM;
* CatBoost;
* quantile regression approaches;
* temporal neural networks;
* specialized statistical time-series models.

Any additional model should be evaluated under the same rolling-origin framework to maintain methodological comparability.

---

## 28.2 Time-Aware Hyperparameter Optimization

The current Ridge and HistGradientBoosting configurations are manually specified.

Future versions could introduce hyperparameter optimization while ensuring that only historical training information is used within each validation window.

This prevents future information from entering the tuning process.

---

## 28.3 Improved Spatial Modelling

The current spatial representation primarily uses station distance.

Additional spatial features could include:

* upstream/downstream relationships;
* neighboring station concentrations;
* river segments;
* catchment characteristics;
* land-use variables.

These variables could provide a more explicit representation of spatial dependence.

---

## 28.4 Hydrological and Environmental Variables

Additional environmental predictors could include:

* rainfall;
* river discharge;
* water temperature;
* flow velocity;
* dissolved oxygen;
* conductivity;
* pH;
* wastewater discharge indicators.

Such variables may help explain short-term NH4 variations that historical NH4 values alone cannot fully capture.

---

## 28.5 Advanced Uncertainty Modelling

Future versions could investigate:

* quantile regression;
* conformal prediction;
* quantile gradient boosting;
* probabilistic forecasting;
* Bayesian models.

These approaches could provide more flexible representations of predictive uncertainty.

---

# 29. Conclusion

**Spatiotemporal Forecasting of River Ammonium Concentrations** implements a complete data-driven framework for environmental water-quality forecasting.

Rather than treating machine learning as an isolated modelling step, the project integrates:

```text
Data Quality
      ↓
Environmental Anomaly Detection
      ↓
Exploratory Analysis
      ↓
Temporal Aggregation
      ↓
Seasonal Modelling
      ↓
Feature Engineering
      ↓
Machine Learning
      ↓
Time-Aware Backtesting
      ↓
Model Comparison
      ↓
Uncertainty Estimation
      ↓
Threshold Analysis
      ↓
Future Forecasting
```

The central methodological principle is:

> **Forecast quality should be demonstrated through realistic out-of-sample evaluation rather than assumed from model complexity.**

Ridge Regression provides a regularized linear modelling framework, while HistGradientBoosting provides a nonlinear tree-based alternative. Both are evaluated under the same temporal backtesting procedure, allowing model performance to be assessed empirically.

The final system goes beyond producing a single point prediction. It provides:

* point forecasts;
* prediction intervals;
* threshold exceedance analysis;
* baseline comparisons;
* station-level diagnostics;
* horizon-specific evaluation;
* seasonal performance analysis;
* automated figures and tables;
* Excel-based numerical results;
* execution logs;
* and reproducible forecasting outputs.

The resulting framework provides a structured foundation for **river water-quality analysis, NH4 concentration forecasting, environmental monitoring, anomaly assessment, and reproducible machine-learning research**.