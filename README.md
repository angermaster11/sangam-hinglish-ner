# Sangam — Hinglish NER with a Small Model

Sangam means confluence — the meeting of two rivers. Here, the two rivers are Hindi and English.

## The problem

Crores of people in India speak Hinglish — Hindi and English mixed in one sentence, in Roman script or Devanagari:

> "Rahul kal Delhi gaya tha, Tata me meeting thi, but traffic bahut tha."

Big AI models are trained mostly on pure English and pure Hindi, so they stumble on the mix: names are missed, translations break, and sometimes there is no answer at all. The usual fix is a bigger model, which means a bigger GPU bill.

This project starts from one question:

> Can a small model, fine-tuned only for Hinglish, do the work of a big LLM on a Hinglish task — at a fraction of the size and cost?

Work in progress. Results will be added as they are measured.
