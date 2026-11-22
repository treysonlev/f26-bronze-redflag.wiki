**Authors:** Cameron Zell

# Glossary & Definitions

Terms are in alphabetical order. Some terms describe planned features that are **not available in this version**.

Definition markdown structure:

1. ***API***: A way for two programs to send requests and answers to each other. The extension uses one to talk to the backend.
2. ***Backend***: The program that runs on your computer and talks to the AI service for RedFlag. It must be running for RedFlag to work.
3. ***BiasStar (Balanced Perspectives Engine)***: A purple underline with a ★ that marks politically divisive topics. The goal is to show sources from different viewpoints. This version shows the explanation only, with no sources.
4. ***Claim***: One statement of fact, such as "The Earth is flat."
5. ***Claim Extraction***: Picking out individual claims from text. In this version, the AI chooses the phrase to underline.
6. ***Confidence Score***: A planned number from 0.00 to 1.00 showing how sure the AI is. Used behind the scenes, but not available in this version.
7. ***Content Script***: The part of the extension that runs inside a webpage. It reads the text and draws the underlines.
8. ***Correctness Score***: A planned number from 0.00 to 1.00 showing how well a claim matches trusted sources. Not available in this version.
9. ***Credibility Score***: A planned rating of how trustworthy a source is. Not available in this version.
10. ***Docker***: A tool that runs programs, such as the database, in a self-contained package.
11. ***DOM (Document Object Model)***: How a browser stores the content of a webpage. RedFlag reads page text from it.
12. ***Flag***: A claim that RedFlag marked. A flag means "verify this claim," not "this is false."
13. ***Flask***: The Python tool used to build the backend.
14. ***Floating RedFlag Button***: The red button at the bottom right of a page. It shows the number of flags and opens the results panel.
15. ***Frontend***: The parts you see: the popup, the underlines, and the results panel.
16. ***LLM (Large Language Model)***: An AI that reads and writes text. RedFlag uses one hosted by the ODU Computer Science department to check page text.
17. ***Manifest V3***: Chrome's current format for extension settings. The RedFlag extension follows it.
18. ***Misinformation***: False or misleading information.
19. ***Passage (Text Node)***: One block of text on a page. RedFlag checks passages one at a time.
20. ***PostgreSQL***: The database program RedFlag uses to save results. It runs in Docker.
21. ***RAG (Retrieval-Augmented Generation)***: A method where trusted facts are looked up before the AI answers. Not available in this version.
22. ***Retrieval***: Looking up stored claims and sources to compare with a new claim. Not available in this version.
23. ***RWP (Real-World Product)***: The full product RedFlag could become. This wiki describes the prototype only.
24. ***Signal Warning***: A yellow underline with a ⚠ for warning signs, such as pressure to share or absolute guarantees.
25. ***SRS (Software Requirements Specification)***: The document that lists what RedFlag must do.