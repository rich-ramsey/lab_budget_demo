This project is a demonstration of a simple budget report that lists and summarises purchases from a lab budget.
It is written in R with quarto.

## aim ##

It is supposed to be very simple, reproducible and version controlled via git.

Each page is a year and each year has two tables so far.  
One table lists purchases and another summarises the overall budget.

If you have any experience with R then you can easily change things it to suit your needs.

## disclaimer ##

There are a million different ways to do a budget.
But this way is simple, reproducible, flexible and free.
It also aligns with the general data science workflow of the lab, so it exploits an existing skill set.

## how does it work? ##

data.R: insert the relevant spending information here. 
Each year is a separate tibble.

report.Rmd: When you want to produce a report knit/render this file.
Each year is a separate section.

The best way to render is at the terminal by typing: quarto render report.qmd

Then that will produce two files: .html and .pdf. 

## changing things ##

All you would need to do is open up the data.R file and change the structure of the data.
Then open the report.qmd file and amend any calculations, summary data that you want to report.
Feel free to style the files as you wish.

## sharing the report ##

I would keep the project private.
Then just share the folder with Emily via dropbox or whatever. 
And every time you update the file, it will change the date at the top of the file.
Therefore, there is no need to inform Emily of any updates, as she will automatically see when the file was last updated. 

## getting started ##

Clone or download the project from github and off you go.
Or just download the data.R and report.qmd files and modify them.

