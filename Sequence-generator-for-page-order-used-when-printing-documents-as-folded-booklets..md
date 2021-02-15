# Custom page order sequence for booklet printing.
## The difficulties of printing documents as folded booklets.
If you have ever tried to make a printed foldable A5 booklet using a pdf, word doc or other, it is often difficult to find a printing setting that will do the job for you. Often users have to customize the sequence of pages to get it properly printed after a few failed attempts. This program automates that data entry task and can be a great help for printing long documents. This program allows users to print a document smaller and use a 75% less paper. 

## The page order sequence generator.
This is a small program used to help print multiple paged documents as foldable booklets.
The program is written in python 3.
This program generates a sequences of page numbers based on n number of pages and first page number based on user entry.
The program runs well for sequences that are up to 5000 pages long as it doesn't create any files.
It creates a sequence that follows this pattern: n,n-1,1,2,n-2,n-3,3,4...n/2.

Users can take the sequence output and then copy it into a program, where the document can print by custom page number order where the pages are printed in a 2 pages per a4 sheet with double sided printing.
Thus the pages can be folded into a booklet and stapled, straight from the printer.
It also includes a user facing GUI and creates two lists of pages for front and back printing if users don't have double sided printing services available.

![](https://i.imgur.com/4yvRRP9.png)