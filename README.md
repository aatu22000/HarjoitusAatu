# SmartWaste – AI that Reduces Food Waste

Final project for the Building AI course

## Summary

SmartWaste is an AI-powered app that helps households and restaurants reduce food waste by predicting ingredient spoilage and suggesting recipes using what you already have. It combines computer vision and machine learning to save food, money, and the planet.

## Background

Every year, about one-third of all food produced is wasted. This happens both in homes and in restaurants, where ingredients expire unnoticed.  
SmartWaste aims to:
* Detect food items using your phone’s camera.
* Predict which ingredients are about to expire.
* Suggest recipes to use them efficiently.

My motivation comes from seeing how much edible food gets thrown away daily. Reducing food waste helps the environment and saves resources.

## How is it used?

Users scan their fridge or pantry with their phone camera.  
The app:
1. Recognizes the food items (using computer vision).
2. Predicts expiration dates based on product type and storage.
3. Suggests recipes based on what’s available and what’s about to spoil.

This helps both:
* **Households** → reduce grocery costs.
* **Restaurants** → manage inventory better.

Example image of food recognition:
<img src="https://media.istockphoto.com/id/1191080960/fi/valokuva/perinteinen-turkkilainen-aamiainen-ja-ihmiset-jotka-ottavat-erilaisia-ruokia-laaja.jpg?s=2048x2048&w=is&k=20&c=dvgQouwntTPwdLwt1nm6wk4p-soURZoe2tSnCUHyZ8I=" width="400">

## Data sources and AI methods

SmartWaste uses:
* **Image recognition** trained on open datasets like [Food-101](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/)
* **Machine learning** to estimate spoilage rate (regression models)
* **Natural language processing (NLP)** to suggest recipe combinations from datasets such as [RecipeNLG](https://recipenlg.cs.put.poznan.pl/)

| Data Type | Source | Use |
|------------|---------|-----|
| Food images | Food-101 | Train image recognition |
| Recipes | RecipeNLG | Generate suggestions |
| Expiration stats | FAO, open databases | Predict spoilage time |

## Challenges

SmartWaste does not solve:
* Packaging waste or food logistics issues.
* Privacy concerns (camera access) must be handled ethically.
* Some foods don’t have visible spoilage cues, limiting accuracy.

Ethical note: user data (images, ingredients) must be processed locally or anonymized to respect privacy.

## What next?

In the future, SmartWaste could:
* Integrate with smart fridges or POS systems.
* Offer personalized sustainability stats.
* Collaborate with food banks to donate surplus items.

To develop further, I’d need help with:
* Building a mobile interface (React Native / Flutter)
* Training a more accurate food classification model
* Designing UX for non-technical users

## Acknowledgments

* Inspired by FAO’s “Save Food” initiative
* Example image of food recognition: https://media.istockphoto.com/id/1191080960/fi/valokuva/perinteinen-turkkilainen-aamiainen-ja-ihmiset-jotka-ottavat-erilaisia-ruokia-laaja.jpg?s=2048x2048&w=is&k=20&c=dvgQouwntTPwdLwt1nm6wk4p-soURZoe2tSnCUHyZ8I=
* Food image dataset: [Food-101 by Bossard et al.](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/) / CC BY 4.0
* Recipe data: [RecipeNLG Dataset](https://recipenlg.cs.put.poznan.pl/) / CC BY-SA 4.0
