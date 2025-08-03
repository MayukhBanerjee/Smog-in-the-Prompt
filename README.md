# Smog-in-the-Prompt
Do Large Language Models Understand Local Pollution?
Unmasking Urban Smog: Verifying Perceived vs. Real Pollution in Delhi Using NLP and LLMs

1. 🔍 Introduction
1.1 Context
Urban citizens often rely on digital platforms and social media reviews (e.g., Trivago, MMT, Google Maps) to evaluate pollution conditions in their locality. However, user perceptions may not always reflect the actual pollution levels recorded by environmental agencies.

1.2 Problem Statement
There exists a gap between perceived pollution (subjective) and actual pollution (objective, sensor-based). Additionally, LLMs (Large Language Models) might echo public perceptions or misrepresent factual data.

1.3 Objectives
Compare real pollution data with perceived pollution from user comments.

Train an NLP model to automatically predict perceived pollution severity.

Evaluate how closely LLMs align with real data vs public opinion.

Analyze possible biases in perception or LLM responses across different regions.

2. 📦 Dataset & Sources
2.1 Real Pollution Data
Source: delhi_aqi.csv (Kaggle, CPCB-aligned)

Features: PM2.5, PM10, NO2, SO2, CO, O3, NH3

Frequency: Hourly → Resampled to Daily

Pollution Index: Custom weighted formula

Labels: Good, Moderate, Poor, Very Poor, Hazardous

2.2 Perceived Pollution Data (To be scraped)
Platforms: Trivago, MakeMyTrip, Zomato, Reddit, Google Maps, Airbnb

Fields: Review text, timestamp, location (if available)

Target: Delhi neighborhoods

2.3 LLM Responses
Models: GPT-4, Claude, Gemini

Prompt examples:

“Is Rohini in Delhi polluted?”

“Describe air quality in South Delhi”

3. ⚙️ Methodology
3.1 Pollution Index Calculation
Weighted aggregation of pollutants

Temporal resampling (hourly → daily)

Label assignment via pollution thresholds

3.2 Perception Labeling Pipeline
Match review date with real pollution label

NLP model trained to classify perceived pollution level from review text

3.3 NLP Modeling
Baseline: TF-IDF + Logistic Regression

Advanced: DistilBERT (Transformer-based) fine-tuned classifier

Input: User comment

Output: Predicted pollution class

3.4 LLM Alignment Analysis
Prompt LLMs with neighborhood-specific questions

Compare responses to:

Real pollution index

Perceived sentiment (from reviews)

Use embedding similarity and manual scoring

3.5 Optional: Bias & Disparity Analysis
Integrate demographic data (income, population)

Analyze whether certain neighborhoods are over/under-represented in perceptions or LLMs

4. ✅ Current Progress
Module	Status
Real pollution preprocessing	✅ Completed
Pollution index + labeling	✅ Completed
Simulated review dataset	✅ Created
DistilBERT model training	✅ Completed
Review–pollution data merging	✅ Working
LLM prompt evaluation	🔜 Planned
Real review scraping	🔜 In Progress
Visualization (heatmaps, timelines)	🔜 Upcoming

5. 🔧 Technical Tools & Stack
Data Processing: Pandas, NumPy

NLP Modeling: Scikit-learn, HuggingFace Transformers, DistilBERT

Visualization: Matplotlib, Seaborn

LLM Testing: OpenAI GPT-4, Claude, Gemini

Planned: BERTopic, VADER, BERT-based emotion models

6. 🧠 Expected Deliverables
Cleaned real & perceived pollution datasets

Trained NLP classifier for pollution perception

Comparison charts: reality vs perception vs LLMs

Report on LLM alignment and bias detection

Dashboard/visuals (optional): Neighborhood heatmaps, sentiment trends

7. 🚀 Future Work
Integrate neighborhood geotagging for location-based trends

Add multilingual support (Hindi-English) for broader review coverage

Deploy a live web interface for LLM vs real data visual exploration

Collaborate with civic bodies to identify "perception gaps" in public awareness campaigns

8. 📊 Impact & Applications
Helps uncover mismatches between public perception and reality

Can guide awareness campaigns or policy by highlighting under-reported hotspots

Provides a framework for LLM auditability and fact-checking in environmental topics

Can be adapted to other urban challenges (noise, water quality, traffic)
