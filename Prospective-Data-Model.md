# Prospective Data Model

This documentation outlines the preliminary data model/structure for this application. This is likely to be amended, as progress is made.

## PresetHeader Table

This table contains the primary information behind a GoPro configuration preset. The data structure is as follows:

| Column Name | Data Type | Data Length | Nullable | Default Value |
| :------------- | :------------- | :------------- | :------------- | :------------- |
| Id | `INTEGER` | N/A | :x: | Seeded PK |
| Name | `TEXT` | 50 | :x: | N/A (value must be supplied) |
| Description | `TEXT` | 100 | :x: | N/A (value must be supplied) |
| CreationDateTimeUtc | `TEXT` | N/A | :x: | `DATETIME('now')` (Sqlite Date) |

An example record may take the form of:

| Id | Name | Description | CreationDateTimeUtc |
| :------------- | :------------- | :------------- | :------------- |
| 1  | Holy Grail Time-lapse | The best settings for day-to-night time-lapses. | 2022-08-24 10:30:00 |
| ...  | ... | ... | ... |