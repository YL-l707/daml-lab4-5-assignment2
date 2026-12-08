# Narrative Openings in Wikipedia Film Plot Summaries



## 1. Dataset overview

This project collects opening sentences from film plot summaries on Wikipedia. The films are selected from the *List of American films of 2025*.

   **· Source**: https://en.wikipedia.org/wiki/List_of_American_films_of_2025

   **· Licence**: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)

   **· Unit of annotation**: one sentence

   **· Pilot dataset**: 20 texts

   **· Scraped dataset**: 69 texts

   **· Main dataset**: 20 texts selected from the scraped dataset

The original article URLs are included in the dataset.



## 2. Permission

I checked the robots.txt and Terms of Use of Wikipedia before scraping.

**robots.txt**: https://en.wikipedia.org/robots.txt

The robots.txt state: Friendly, low-speed bots are welcome viewing article pages, but not dynamically-generated pages please.

User-agent: *, ordinary film article pages are not disallowed.

I only collected texts from ordinary Wikipedia article pages and used time.sleep(1) to wait at least 1 second between requests.

**terms of use**: https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use

Section 4 restricts abusive or disruptive automated access. This project only collected a small number of public article pages for educational purposes.

Section 7 states: Any reuse must comply with the underlying license(s).

Wikipedia texts are generally available under CC BY-SA 4.0, and Section 7 allows attribution through the URLs of the original articles.

So, the Wikipedia texts in this dataset are shared under CC BY-SA 4.0. The original article URLs are included in each CSV file for attribution.

The original texts were processed by extracting the opening sentences, removing reference numbers and correcting scraping errors.

Licence: https://creativecommons.org/licenses/by-sa/4.0/

The dataset contains publicly available film plot summaries and does not involve the collection of private personal data.



## 3. Scraping and cleaning

For the pilot round, I manually collected 20 opening sentences from the Plot sections of 20 film articles.

For the scraping round, I used requests and BeautifulSoup to collect film titles and URLs from the four tables on the film list page. I removed duplicate URLs and excluded the films used in the pilot round.

I downloaded the selected film pages with an interval of at least 1 second between requests. Pages without a Plot section were skipped. The first paragraph of each Plot section was extracted.

There were several problems with the scraped texts:

   · Some words were joined together because I used get_text(strip=True).

   · Some reference numbers remained in the text.

   · Some sentences were incorrectly split, especially those containing abbreviations or names with full stops, I was not sure why this happened.

I used regular expressions to remove reference numbers and NLTK to extract the first sentence of each paragraph. I also manually checked and corrected the text in the CSV file.

The final scraped dataset contains 69 opening sentences, some cleaning errors may still remain.



# 4. AI use clarification

When writing the scraping code, I tried to  use regular expressions to split paragraphs into sentences based on punctuation marks (.?!).

At first, I wrote: 

sentences = re.split(r".+[.?!]\s+", text)

But it did not work as expected. I asked ChatGPT (GPT-6.2, 2026-12-03) why my code did not work and explained what I wanted to do.

ChatGPT explained that .+ could match a large part of the paragraph instead of identifying sentence boundaries. It suggested using:

sentences = re.split(r"(?<=[.?!])\s+", text)

I did not fully understand this expression at first, so I asked ChatGPT again to explain each part of it. I also used the following website to learn more about regular expressions:

https://tool.oschina.net/uploads/apidocs/jquery/regexp.html

But, this method still caused problems with abbreviations and names, I later used NLTK to extract the first sentence.

I also used ChatGPT to check whether this README.md has typo.



## 5. Motivation and research question

Film plot summaries may introduce stories in different ways. Some introduce the characters first, while others describe the background of the story or a specific event. However, a sentence may contain different types of information at the same time. Different readers may also focus on different information when reading the same sentence.

The main research question is:

**How do Wikipedia film plot summaries introduce stories in their opening sentences?**

An additional interest is how different readers interpret the main information provided by the same sentence.

Each sentence is assigned one of four labels:

   **· character**: the sentence mainly introduces the characters, such as their identity, personality, relationships, background or personal situation.

   **· setting**: the sentence mainly introduces the environment or background conditions in which the story takes place, such as time, place, social context or the rules of the story world.

   **· event**: the sentence mainly introduces a specific action, event or experience from which the story begins to unfold.

   **· other**: the sentence cannot clearly be classified into any of the above categories, or there is no clear main focus.

The annotation focuses on the meaning of the whole sentence and what information it mainly provides to the reader about the story.



## 6. Pilot annotation and agreement

The 20 sentences were annotated by two annotators using version 1 of the annotation guidelines.

The inter-annotator agreement is calculated in analysis.ipynb.

   · Percentage agreement: 75%

   · Cohen's kappa: 0.627

The results show agreement beyond chance, but there were still differences in how the annotators classified some sentences.

The main disagreements were between character, setting, and event. Some sentences introduced characters and their actions while also providing background information about the story.

For example, in the opening sentence of *The Fantastic Four: First Steps*, one annotator focused on the introduction of the characters, while the other focused on the world in which the characters were celebrated as superheroes.

Based on the pilot results and my classmate's feedback, I made the following changes to the guidelines:

   · Clarified the definition of setting to avoid confusion with stage setting.

   · Removed the rule about regular activities and specific events, because it did not clearly distinguish setting from event.

   · Emphasized the meaning of the whole sentence rather than individual parts of the sentences.

The purpose of these changes was to reduce ambiguity in the guidelines, rather than to eliminate all differences in interpretation.

One limitation of the pilot round is that my classmate could see my labels in the shared spreadsheet because I forgot to remove my labels. Therefore, the two sets of annotations may not have been fully independent.



## 7. Main round

I selected 20 texts from the scraped dataset and annotated them using the revised guidelines.

I found the revised guidelines slightly easier to use, but I still hesitated between different labels.

For example, when a sentence introduced a character's occupation, I tended to choose character because occupation can be part of a character's identity.

For text 13, I hesitated between setting and event. I chose setting because I thought the description of the distant and barren planet was more important than the action of waking up.

For text 32, my first impression was character, but I finally chose setting after considering the meaning of the whole sentence. I thought the sentence mainly introduced the background of the family's life.

The revised guidelines helped me understand the labels better, but it was still difficult for me to decide which information was the most important when a sentence contained different types of information.



## 8. Repository Structure

   pilot.csv: 20 manually collected sentences with annotations from two annotators.

   data.csv: 69 scraped and cleaned texts.

   main.csv: 20 texts selected from data.csv and annotated using guidelines_v2.

   Annotation guidelines_v1: guidelines used for the pilot annotation.

   Annotation guidelines_v2: revised guidelines based on the pilot results and feedback.

   analysis.ipynb: calculation of inter-annotator agreement.

   scrape.ipynb: code for scraping and automatic text cleaning.

   requirements.txt: required Python libraries.

   .gitignore: files excluded from the repository.

   README.md: documentation of the project.



## 9. Classmate

My classmate: Yanrong Zhu

