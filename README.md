# daml-assignment-2

## Permission

I checked [English Wikisource’s robots.txt](https://en.wikisource.org/robots.txt).
The general rules include:

```text
User-agent: *
Disallow: /w/
Disallow: /wiki/Special:
```

None of the disallowed paths match the individual tale URLs I used.
The scraper waits at least one second between requests.

[Wikisource’s reuse guidance](https://en.wikisource.org/wiki/Wikisource:Reusing_Wikisource_content)
says that “if the original work has entered the public domain the transcription
here is also public domain.” Wikisource marks the Joseph Jacobs collections I
used as public domain, so the story texts are included in the repository

##Scraping

All pages scraped can be found as part of the URLs sheet along with the date on which they were scraped. I had issues focusing on including only two paragraphs and excluding some notes and headers from the content so they still remain in the text and they appear as full text stories. For this reason for the second annotation I had to explicitly mention this.

## The Annotation Task

The task was to look at how female characters are introduced in Celtic fairy tales. The data is supplemented by English fairy tales from the same collection by Joseph Jacobs. It provides an interesting insight into how female characters appear in Celtic and English folklore, for example, through the updated guidelines one can see that they are often introduced in a descriptive manner. One can see that this may be part of the storytelling traits of the time, or later look at how they might compare to other characters.

## The Pilot

Our agreement on the initial labeling phase was approximately 80 percent (see analysis), which is not totally unclear but I definitely saw there were some changes I needed to make for clarity. For example, stories where the characters weren't human weren't clarified, I also saw that the "other" category was initially too broad, so I split that into two separate categories. Additionally, I felt it didn't make sense to exclude if the character was later named in the excerpt so I gave that priority over the other categories should it occur.

## Main

In the main annotation project the revised guidelines were easier to apply. Giving the named category priority gave better variation whilst clarifying what qualifies as descriptive helped with labeling, and clarifying that the character did not have to be human resulted in less absences.

## Assistance

Thank you to my classmate Erin Leung who helped annotate my data in the pilot round. I used ChatGPT to help me with understanding and adapting the coding for scraping and for troubleshooting. I also used it to help me draft the initial guidelines-v1 and helped me to understand which permissions I had.

