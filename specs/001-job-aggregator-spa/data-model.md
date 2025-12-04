# Data Model: Job Aggregator SPA

## Entities

### JobListing

-   id: string (source identifier, e.g., `${source}:${sourceId}`)
-   title: string
-   company: string
-   location: string (free text)
-   postedDate: ISO 8601 date string
-   techTags: string[] (e.g., ["react", "node", "aws"])
-   seniority: enum {"Intern", "Junior", "Mid", "Senior", "Lead", "Principal", "NA"}
-   salary: {
    min?: number,
    max?: number,
    raw?: string
    } (optional; some sources provide ranges or free-text)
-   url: string (external link to original posting)
-   summary: string (short HTML or plain text snippet)
-   source: string (identifier of source aggregator)

Indexes (MongoDB):

-   index on `techTags` (multikey) for tag filtering
-   index on `seniority`
-   index on `salary.min` and `salary.max` (if used for numeric range queries)

### FilterSet (client-side)

-   techTags: string[]
-   salaryMin?: number
-   salaryMax?: number
-   seniority?: string[]
-   searchQuery?: string
-   page?: number
-   perPage?: number

## Validation Rules

-   `url` must be a valid HTTP/HTTPS URL
-   `postedDate` must parse as a valid ISO date
-   `techTags` items should be lowercased and normalized
-   `salary.min` <= `salary.max` when both provided

## State Transitions

-   Listings are created/updated during ingestion from external sources.
-   Listings may be flagged as `archived` or `removed` if source no longer returns them (optional future work).
