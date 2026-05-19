# Retail Item Recommendation System

## Overview
A recommender-system notebook using transactional retail data, user-item matrices, cosine similarity, and recommendation evaluation.

## Problem Statement
Retail platforms need item and user recommendations that can surface relevant products from historical purchase behavior.

## Features
- Excel data loading and cleaning
- User-item and item-user matrices
- Cosine similarity recommendations
- Precision@K and Recall@K evaluation

## Tech Stack
- Python
- Pandas
- Scikit-learn
- OpenPyXL

## Dataset
- Rec_sys_data.xlsx

## Models / Algorithms
- Collaborative filtering
- Cosine similarity
- Item-based recommendation

## Results
One notebook output includes Precision@10 and Recall@10 values for a sample run; rerun the notebook to verify on the current dataset.

## Project Structure
- notebooks/
  - retail-item-recommendation-system.ipynb

## How to Run
- `pip install -r requirements.txt`
- `jupyter notebook notebooks/retail-item-recommendation-system.ipynb`

## Screenshots / Demo
Screenshots or demo media can be added after deployment.

## Future Improvements
- Add train/test split strategy for recommenders
- Create API endpoint for top-K recommendations
- Add ranking metrics across multiple K values

## Author
Ramadan Mohamed Hassan
