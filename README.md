# WebARAM Armenian Traditional Songs Scraper

This project extracts structured metadata from the WebARAM collection:
https://webaram.com/en/thematique-musique/chants-populaires-et-traditionnels

## About
This repository is part of Open Data Armenia, an initiative focused on collecting, structuring, and publishing open metadata about Armenian heritage collections worldwide.

It is part of **Open Data Armenia**, an initiative focused on collecting, cleaning, and publishing open datasets related to Armenian cultural heritage worldwide.

## About the collection

The dataset represents traditional and popular Armenian songs preserved in archival audio formats (vinyl records, historical recordings, etc.).

Each item corresponds to a specific recording and may include:
- performer information
- musical styles
- instruments
- historical recording details
- audio playback links

## Output

The scraper generates two structured datasets:

- CSV — easy to open and analyze
- JSONL — suitable for pipelines, databases, and APIs

## Fields

title  
item_url  
description  
translated_title  
year  
format  
face (vinyl side A/B)  
editor  
styles  
musicians  
instruments  
duration  
audio_url  

## Data approach

The dataset is intentionally cleaned:
- only meaningful metadata is kept
- website UI elements and repeated labels are removed
- empty or decorative fields are excluded

This makes the dataset suitable for:
- digital humanities research
- music and ethnographic analysis
- cultural heritage projects
- archival exploration

## Usage

Install dependencies:

pip install -r requirements.txt

Run scraper:

python main.py

Generate repository documents:

python documents.py

