# Overview

Command-Search allows developers to search a shared command history like the [find](https://linux.die.net/man/1/find) command in Linux.

# Architecture

![](https://docs.google.com/drawings/d/e/2PACX-1vSbt9JnPC2CfiZZV6XmYH9lGNKMbhoyaSj2rXboAmnBFeuhqYYf6qpFRD1-2DtJyPPhOUzSq-4897Xv/pub?w=1440&amp;h=576)

* **Contributor** uses **uploader** to upload their command history onto a blob storage place.
* **Publisher** are executed every T days (or triggered by a developer). It organized the command histories, and store structured data for searching in **database**.
* **User** visit our **web server** to access the tool.

# Blob Storage

gs://command-search/

# Uploader

Uploads $HISTFILE file gs://command-search/histfiles/ and write meta entry to database.