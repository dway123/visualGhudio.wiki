## Steps
1. Download daily GitHub usage data - ex. http://data.gharchive.org/2015-01-01-{0..23}.json.gz
2. Preprocess the data
3. Query type = PushEvent, distinct repository ids, repository's languages_url
4. Download response from languages_url - ex. https://api.github.com/repos/benhc123/cjdns/languages
5. Normalize data
6. Put it into the database

## What to put in DB
* repository ID
* commit messages, commit date
* push date
* languages

## DB schema
* unique_id
* timestamp
* repo_metadata - [repo_id, repo_name, language_url, number_lines]
* languages - [language as key, % as value]

## Implementation
```python
# Build entry and insert it to the db
repo_metadata = build_repo_metadata(repo_id, repo_name, language_url, number_lines)
entry = build_entry(delayed_time, repo_metadata, language_frequency)
database = db.Database()
database.insert(entry)
```

## Resources
* [EventTypes](https://developer.github.com/v3/activity/events/types/#pushevent)
* [commit example json](https://api.github.com/repos/ShivamKukreja/json-to-yaml/commits/eabd2a90a174a90d02525354f531ba835f537253)