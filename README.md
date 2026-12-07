# Music study

This project is a side story from the [class project](https://github.com/Isabelle333/billboard-musicbrainz-extract), which our team prepared for the Data Science practical seminar. 

Originally, we studied music chart dynamics in the 21st century. I was interested in looking closely at the rich dataset we found along the way.

## Structure

```
.
├── COPYING.md
├── eda.ipynb
├── main.py
├── makefile
├── pyproject.toml
├── README.md
├── REPLICATION_SEQUENCE.md
├── SCHEMA_SEQUENCE.md
├── TIMESTAMP.md
├── uv.lock
```

## Dataset

The MusicBrainz Database is built on the PostgreSQL relational database engine and contains all of MusicBrainz' music metadata. This data includes information about artists, release groups, releases, recordings, works, and labels, as well as the many relationships between them. The database also contains a full history of all the changes that the MusicBrainz community has made to the data.

Dataset is taken from [MusicBrainz](https://musicbrainz.org/doc/MusicBrainz_Database).


## Execution Plan
1. Download mbdump.tar.bz2 and mbdump-derived.tar.bz2 from [here](https://data.metabrainz.org/pub/musicbrainz/data/fullexport/).
2. Run [ETL notebook](MusicBrainz_Dataset_Preparation.ipynb) first to obtain necessary files.
3. Run [EDA notebook](eda.ipynb) to get the same results^*.

*You may need HuggingFace account to download embeddinggemma-2 model

## Main results
- Number of songs released by type
![number of songs released type](<number of songs released type.svg>)
- Number of songs added to MusicBrainz db every year
![number of songs released every year](<number of songs released every year.svg>)
- Number of songs each genre family added to db
![number of songs released 2](<number of songs released 2.svg>)

Additionally, you can explore interactive visualisation of the embedding clusters [here](https://e217320b-e95f-4902-b376-ddd38205aeff.plotly.app/)