This page details the functional and non-functional requirements of EtymoMap, in non-increasing order of importance.

## Functional requirements

#### 1. User can search for any English word and view various etymological and linguistic metadata.

#### 2. User can visualize the etymology tree of any English word.

#### 3. User can visualize the etymological evolution of an English word on a map or globe interface.

#### 4. User can view ancestor word forms of the selected word.

- This would likely be part of the etymology tree and/or the timeline/

#### 5. User can visualize the language-family composition of a word.

- This would show which language families its ancestor words come from (i.e. 50% Romance, 50% Germanic; 25% Old French, 25% Latin, 50% Old Norse).

#### 6. User can view the IPA spelling of a word.

#### 7. User can play daily or recurring linguistic games. These may include:

- Guess the language families of a word.

- Guess the word given its ancestors.

- Guess the word given its etymology tree.

#### 8. User can view a visualized timeline of the word's evolution.

#### 9. User can read about the history of word and how it entered the modern English lexicon.

#### 10. Semantic drift: user can see how the meaning of the word has shifted throughout history.

#### 11. Sentence analysis: user can type an entire sentence and receive linguistic annotations.

- This could include cognate substitution, a feature where a user could opt to substitute words for similar words of different linguistic origins.

#### 12. User can read informative blog-posts about various topics in linguistics. Such article topics may include:

#### 13. User can read the latest academic linguistics publications.

#### 14. Data sources must be transparently accredited.

#### 15. Get combined trees of multiple words (show shared history and divergence)

- History of the English Language

- Overview of the International Phonetic Alphabet

- About EtymoMap: How the App Works

- All About the Great Vowel Shift

- Anglish: English Revised?

- Intergermanic: A Close Look at this Pan-Germanic Lingua Franca

- Where did Þ go?

- Sound Laws: How Phonemes Shift Over Time

#### 13. User can submit suggestions, bug reports, or questions through a feedback form.

#### 14. User can read a changelog.

#### 15. Advanced mode for academics, which would include rich features such as:

- Computing sound change laws throughout a word's evolution

- Querying a word's cognates and sister forms

- Detailed glossary: turn EtymoMap into an authoritative repository for linguistic research

- Search for historical word forms

#### 16. User can search for a word by its phonetic spelling rather than its lexicographic spelling.

#### 17. Use of embedding spaces to provide rich computational-linguistic features.


## Non-functional requirements

#### 1. EtymoMap will provide fast, responsive, and flexible word search.

#### 2. Errors will be handled gracefully, providing maximum visibility and not impeding a user's actions.

#### 3. EtymoMap will be up and running 24/7 barring maintenance and hardware failures.

#### 4. EtymoMap will provide near-instant information retrieval, especially for common words.

#### 5. The user interface will be minimal and intuitive with a clear separation of concerns.

#### 6. The user interface will be lightweight and shall not lag or stutter.

#### 7. The user interface will be responsive to a diverse array of device sizes.

#### 8. EtymoMap will display a maintenance page in the event of server downtime.

#### 9. EtymoMap will containerize its server, client, and data components for seamless deployment.

#### 10. EtymoMap will monitor its performance and display these metrics in a developer-viewable dashboard.