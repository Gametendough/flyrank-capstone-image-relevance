# Design Doc

## Problem
Match images to blog posts based on visual meaning rather than filenames or keywords, using a mismatch guard to reject lookalike mismatches (such as a crocodile for an alligator post) and safely report when no confident match exists.[cite: 1, 2, 4, 13]

## Data Model
Validate vision model output as JSON containing `subject`, `category`, `attributes`, `caption`, and `confidence`.[cite: 3] Store images, tags, embeddings, posts, suggestions, and approvals/rejections in PostgreSQL with appropriate indexes.[cite: 5, 7]

## API Surface
Provide endpoints to start and check batch jobs, fetch ranked and guarded image matches (`GET /posts/:id/images`), and approve or reject suggested matches.[cite: 4]

## Layer Sketch
Keep HTTP routes separate from business logic (batch processing, embeddings, and the mismatch guard) and database queries.[cite: 4, 9]

## Non-Goal
Do not build a full frontend UI; validated endpoints and a simple table or response view are enough.[cite: 2, 5]