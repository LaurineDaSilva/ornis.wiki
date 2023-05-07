# Needs Analysis

## Data Model

## Bird entity

![Ornis - Bird ER diagram](https://user-images.githubusercontent.com/107263089/236669502-8c1eb998-ad4c-4c0c-a61b-c605f083d224.jpg)

## Data Dictionary

### Bird list display

|Conceptual Name | Generic Data Type | Management Rules |
|----------------|-------------------|------------------|
|Vernacular name | TEXT              | required, alphanum, length [1, 100], unique for a given bird|
|Scientific name | TEXT              | required, alphanum, length [1, 100], unique for a given bird|
|Image URL       | TEXT              | required, alphanum, length [1, 255], unique for a given bird| 