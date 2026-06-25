# README for cross-checking with PubMed citations

## Summary

This is the workflow to cross reference PubMed citation and IGVF awards and labs information. The goal is to identify publications citing IGVF awards but are not submitted to the portal. The output will be the following:

* Citation information parsed (abstract, title, authors, types, all grants, IGVF grants) as JSON objects, with PMID as the key
* A subset of the citation that are not on the portal
* A list of IGVF users, their labs, and the associated award(s)
* A list of non-submitted citations with any matchable authors and their grants and publications that aren't matchable
* A manually annotated citation list to identify unmatched authors

## Setup: Flat files and other information needed

1. Download the entire PubMed citation search results into a flat file using the webpage's download option.
   1. "Save" >> "Selection: All results" and "Format: PubMed" (buttons right below the search bar)
2. Download [the portal users data fully embedded](https://api.data.igvf.org/search/?type=User&status!=deleted&frame=embedded&limit=all) as JSON.
3. Download [the portal labs data fully embedded](https://api.data.igvf.org/search/?type=Lab&status!=deleted&frame=embedded&limit=all) as JSON.
4. Download [the portal publication data fully embedded](https://api.data.igvf.org/search/?type=Publication&status!=deleted&frame=embedded&limit=all) as JSON.

## Examples

* For an example full run output, check [WRN-1225](https://igvf.atlassian.net/browse/WRN-1225). The ticket contains the output files.
