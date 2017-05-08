## Searching in pdf files

Bib allows to search in the text of pdf files by caching the
textual content of the pdf file in a database field. This requires a
pdf text extraction utility called  **pdftotext** to be installed on
the server which runs the TYPO3 system. **pdftotext** is part of the
**xpdf** or **xpdf-utils** package. Neither **xpdf** nor **pdftotext**
are part or extensions of TYPO3 or PHP but independent programs that
must be installed by the administrator of the underlying operating
system.

The automatic pdf text extraction can be enabled in the TypoScript
template. In the **Configuration/Reference** section there is a
description of the neccessary variable settings for that under `plugin.tx_bib_pi1.editor.full_text`.

Please note that the text extraction only works when using the
frontend editor. If the backend is used to edit od add a reference
entry then the pdf-text-cache-field does not get updated or filled at all.


## Database layout

The bib database consists of three tables which are as follows.

* tx_bib_domain_model_reference
* tx_bib_domain_model_author
* tx_bib_domain_model_authorships

`tx_bib_domain_model_reference` contains most information e. g. title,
publisher, citeid, url, etc. but not the authors.

Author names are stored in `tx_bib_domain_model_author` and authorships of a publication are
stored in `tx_bib_domain_model_authorships`. This means `tx_bib_domain_model_authorships` connects between
`tx_bib_domain_model_reference` and `tx_bib_domain_model_author`.


## Useful SQL queries

The following SQL queries may be handy to analyse or modify the
publication reference database.

### Show all author names

```
SELECT pid,surname,forename
  FROM tx_bib_domain_model_author
  ORDER BY pid,surname;
```

### Show the authors of a publication with id XXX
```
SELECT tx_bib_domain_model_author.surname,tx_bib_domain_model_author.forename
  FROM tx_bib_domain_model_author
  JOIN tx_bib_domain_model_authorships
    ON tx_bib_domain_model_authorships.author_id=tx_bib_domain_model_author.uid
  JOIN tx_bib_domain_model_reference
    ON tx_bib_domain_model_authorships.pub_id=tx_bib_domain_model_reference.uid
  WHERE tx_bib_domain_model_reference.uid=XXX
  ORDER BY tx_bib_domain_model_authorships.sorting;
```
### Show the number of authors per publication
```
SELECT tx_bib_domain_model_reference.uid,count(tx_bib_domain_model_author.uid)
   FROM tx_bib_domain_model_author
   JOIN tx_bib_domain_model_authorships
     ON tx_bib_domain_model_authorships.author_id=tx_bib_domain_model_author.uid
   JOIN tx_bib_domain_model_reference
     ON tx_bib_domain_model_authorships.pub_id=tx_bib_domain_model_reference.uid
   WHERE tx_bib_domain_model_reference.deleted=0
   GROUP BY tx_bib_domain_model_reference.uid;
```

### Show the number of publications per author
```
SELECT tx_bib_domain_model_author.pid,
      tx_bib_domain_model_author.surname,
      tx_bib_domain_model_author.forename,
      count(tx_bib_domain_model_reference.uid)
 FROM tx_bib_domain_model_author
 JOIN tx_bib_domain_model_authorships
   ON tx_bib_domain_model_authorships.author_id=tx_bib_domain_model_author.uid
 JOIN tx_bib_domain_model_reference
   ON tx_bib_domain_model_authorships.pub_id=tx_bib_domain_model_reference.uid
 WHERE tx_bib_domain_model_reference.deleted=0
 GROUP BY tx_bib_domain_model_author.uid
 ORDER BY tx_bib_domain_model_author.pid,
      tx_bib_domain_model_author.surname;
```
