# Concept and Data Model
## Excel 
### First metadata was collected in a Excel spreadsheet with four main tabs: Book_Data, Edition_Data, Cover_Motiv and Cover_Color  
### 1. Book_Cover: shows the five chosen works: 
![Book Data](images/excel_metadata_1.jpeg)
### 2. Edition_Data: contains information for 15 editions as well as their covers, so 3 editions per work: 
![Edition_Data](images/excel_metadata_2.jpeg)
### 2. Cover_Motiv: this tab contains information on the motifs, that are depicted on each cover. The motifs are classified using the categorization system of [iconclass.org](https://iconclass.org/0):
![Cover_Motiv](images/excel_metadata_3.jpeg)
### 2. Cover_Color: this tab shows the predominant color shades on each cover. The colors are recognized and categorized into color groups using [colorui.io](https://colorui.io/):
![Cover_Color](images/excel_metadata_4.jpeg)

### Advantages: 
+ User friedly, doesn’t require special programming knowledge 
+ Good overview though lines and colons 
+ Different worksheets for data separation 
+ Sorting and filtering Data is easy 
### Disadvantages:
- Spreadsheet not fitting for managing relations 
- Requires manual updates
- Lacks relational structure 
- Works rather for a small scale

## Tropy 
### Additionally [Tropy](https://tropy.org/) , a tool for management and documentation of pictures was used. Tropy extends Excel, by focusing specifically on images.
- Metadata can be directly connected to its image 
- Tags can be set for categorization
  
![Tropy 1](images/tropy_1.jpeg)

## Draw.io 
### Allows the visual representation of entities and the relationship between them

### A conceptual data model visualizing the four entities was created using draw.io extension inside VSC
- WORK: represents the literary work 
- EDITION: represents the published edition of a work
- MOTIF: represents the motifs depicted on the book covers
- COLOR: represents the main colors on a cover

![draw.io](images/DHLab_data_model_drawio.png)
### 
### Advantages: 
+ User friedly, easy to use navigation
+ Visually clear presentation of entities and their relationship
+ Relationship 
+ Diagrams can be easily modified and exported 

### Disadvantages:
- The diagram is a visual representation, not a database 
- Complex big models can be confusing
  

## Explore the Workflow
- [Data Analysis](analysis.md)
