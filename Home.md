Welcome to the poc-lsa-model wiki!

Hi and welcome, this poc intends to use a custom [LSA](https://en.wikipedia.org/wiki/Latent_semantic_analysis) algorithm to group news coming from different argentinian news sites. This is based and inspired on Sandy Ryza's Advanced Analytics with Spark O'Reilly book, taking on chapter 6 with a 46GB Wikipedia plain text parsing and grouping articles by the content which they speak upon.

The whole process is done by polling the RSS channels published by the newspapers, and later scrapped leveraging the RSS feed information. This all sinks down to a Mongo data base.

This is later presented on a fancy frontend that makes no distinction between users and offers the same quality information for everyone!

We are:

 - Rodrigo López Dato
 - Alan Szpigiel
 - Nicolás Kovalsky
 - Guido Kuznicki
 - Tomás Duhourq