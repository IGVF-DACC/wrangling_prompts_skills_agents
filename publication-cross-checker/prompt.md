# Workflow prompts

## 1. Identify publications that are not on the portal

### Step 1: Parse out PubMed objects

1. In portal_docs/publications/ref_files/pubmed-HG011966gr-set.txt, each citation is listed as multiple rows with some capital letters followed by "-". A new citation starts after a blank new line. The following info needs to be parse out into a set of JSON objects. The following is a list of the 2-3 letter acronym to JSON object names and they need to be parsed and collected.
   1. publication_identifiers (list)
      1. line starts with PMID: parse the numeral ID after the hyphen, , strip trailing spaces, and append "PMID:`<numeralID>`" to the list
      2. line starts with AID and ends with [doi] >> extra the string between the hyphen after AID and before [doi], strip trailing spaces, and append "doi:`<parsed string>`" to the list
   2. title (str)
      1. line starts with TI: parse the long text string value after the hyphen
   3. abstract (str)
      1. line starts with AB: parse the long text string value after the hyphen
   4. authors
      1. find all lines start with FAU, append each last name, first name entry after "-" to the list
   5. grants
      1. each line start with GR, split the string value after "-" by "/" and take the first element which contains [A-Z]+[0-9]+\-* (any combination of upper case letters and integers, may or may not have symbols like a hyphen). If the return value from 1 is a comma-joined list, split that by comma, and add to the same grants list
   6. Do the parsing above for every citation object, and construct a JSON file that looks like this:

```JSON
{
 "<PMID:numeric_value>: {
  "publication_identifiers": [],
  "title": "",
  "abstract": "",
  "authors": [],
  "grants": []
   }
}
```

### Step 2: Identify publications not on the portal (N=309)

1. In portal_docs/publications/ref_files/IGVF_publications.json, "@graph" has a list of publication JSON objects. The identifiers are "publication_identifiers", which can have 1-3 entries, split them by comma to get each full identifier (database:ID), and then split by colon to get the identifier ID. The identifies will be one of these following: `PMID:xxxx`x, `PMCID:xxxxx`, and `doi:xxxxx`.
   1. Create an output JSON file called pubmed_objects_step2_not_on_portal.json
   2. If one of the identifiers starts with PMID, then use the full string to match an entry in portal_docs/publications/files/pubmed_objects_step1.json.
      1. If found an exact match, it is already imported.
      2. If not, check if the publication_identifiers list also has `doi:xxxxx` included.
         1. If not, add the JSON object to the output file
         2. If has doi identifier, check it against the "publication_identifiers" array in objects in portal_docs/publications/files/pubmed_objects_step1.json.
            1. If the doi identifiers match, the object has been imported
            2. If no match, add the JSON object to the output file
2. Save the pubmed_objects_step2_not_on_portal.json to /files/

### Step 2.5: Add publication types

In portal_docs/publications/files/pubmed_objects_step1.json, add a new property called "publication_types" which is an array. Go through the keys "PMID:xxxx", use the xxxxx to locate the citation in portal_docs/publications/ref_files/pubmed-HG011966gr-set.txt. Then find lines start with "PT", append the values after "-" to this array. Update this file.

In portal_docs/publications/files/pubmed_objects_step2_not_on_portal.json objects, add a new property called "publication_types" which is an array. Go through the keys "PMID:xxxx", use the xxxxx to locate the citation in portal_docs/publications/ref_files/pubmed-HG011966gr-set.txt. Then find lines start with "PT", append the values after "-" to this array. Update this file.

## 2. Identify IGVF grants and related authors cited in unimported publications

### Step 1: Identify each user and PI with their associated grants

Build a JSON file that lists each user and their associated grants.

1. Iterate through each user object in portal_docs/publications/ref_files/IGVF_users.json, find their lab name "@id" and the user "title" ("`<first name>` `<middle initial if available>` `<last name>`). Reformat "title" to be "`<last name>`, `<first name>` `<middle initial if available>`"
2. Find the lab @id in portal_docs/publications/ref_files/IGVF_labs.json, then iterate through the "awards" property, and append "name" values to a list.
3. Construct user+grant objects that have this format and save output to /files/users_labs_awards_parsed.json

```JSON
{
   "<last name>, <first name>": {
      "lab": "@id" value,
      "awards": the list of "awards.name" values
   }
}
```

## 3. Try to identify associated labs, awards, and users listed in the publication citation

### Step 1: Match authors in citation to user/lab/award list

award_list: portal_docs/publications/ref_files/IGVF_award_list_only.txt
user_and_award_file: portal_docs/publications/files/users_labs_awards_parsed.json
citation_file: portal_docs/publications/files/pubmed_objects_step2_not_on_portal.json

The output file should follow this JSON format:

```JSON
{
   "PMID:xxxx": {
      "IGVF_authors": {
         "<last name>, <first name> <middle initial if available>": {
            "lab": "",
            "awards": "",
         }
      },
      "publication_types": []
   }
}
```

1. Iterate through the citations and use each author in the "authors" list to do:
   1. In citation_file, look at each object's "grants" array. If any of the award IDs in award_list match part or full to entries in the array, this paper has a grant of interest. For example, HG012041 is a grant ID in award_list, but its entry in the citation_file is U01HG012041 or U01 HG012041.
      1. If match, iterate through its "authors" list. Match each author to the name keys of user_and_award_file objects.
         1. If match, add this autor info to the JSON file in the format dictated above
            1. If no match
               1. The citation_file author value contains a middle initial (e.g., Reddy, Tim E) OR the user_and_award_file name key contains a middle initial
                  1. Remove the middle initial, re-try the match
                     1. If match, add this autor info to the JSON file in the format dictated above
                     2. If no match, skip this author
               2. The citation_file author value contains a first name initial and full middle name (e.g., Corces, M Ryan) OR the user_and_award_file name key contains contains a first name initial and full middle name
   2. If a particular "PMID:xxxxx" do not have any author match, save it `{"PMID:xxxx": {"status": "No match found", "awards": [], "publication_types": []}}`.
   3. Save the output to /files/users_to_citation_match.json. Group the matched ones under a parent "matched", and the unmatched ones under a parent "unmatched"

### Step 1.5: Add Journal article information

Use portal_docs/publications/files/pubmed_objects_step2_not_on_portal.json, update objects in portal_docs/publications/files/users_to_citation_match.json with the corresponding "publication_types", using the "PMID:xxxx" as the lookup key.

### Step 3: Manually resolve unmatched

Total PMIDs: 309
Matched PMIDs: 277
No match found: 32

The manual results will be in portal_docs/publications/files/no_match_found_check.json. In the portal_docs/publications/files/no_match_found_check.json, do the award check in Ln 89 for each unmatched PMID:xxxx, and update the file to be this format:
