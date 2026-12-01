# How I run a large refactor with Cursor

At Fairground I upgraded ag-Grid and rewrote our tables into a single shared table component, which replaced the separate tables on 7–8 pages. Along the way I cut frontend build time by 50%. Here's how I did it with Cursor, and how I'd run the same kind of migration for a customer.

## 1. Plan with Cursor before writing code

I started in conversation, not in the editor. With the codebase indexed, I had Cursor walk me through every page that rendered a table, how each one configured ag-Grid, and what each one needed that the others didn't. Out of that came a plan: one shared component with a small, explicit set of props, and a list of every page that had to move onto it.

The plan is the most valuable thing the AI produced. It's cheap to change at that stage and expensive to change later.

## 2. Review the plan with senior engineers

Before implementing anything, I took the plan to senior engineers on the team. They know things the codebase doesn't show: which pages are fragile, which customers rely on a particular table behaviour, and what's planned next. Their review changed the plan before it could change the code. This step is the reason the migration didn't turn into a rewrite of the rewrite.

## 3. Implement one page at a time

With the plan agreed, I built the shared component, then moved the pages onto it one by one, using Cursor for the edits and reviewing each diff myself. Every page that moved was one fewer place that could drift from the others. The ag-Grid upgrade happened once, inside the shared component, instead of 7–8 times.

## 4. Measure the build, then cut it

The build-time win came from two changes:
- **Splitting the grid into its own bundle,** so the heavy ag-Grid code stopped loading with everything else.
- **Changing how we packaged images and the icon library,** which had been pulled into the build in full.

Together they cut build time by 50%.

## What I'd keep for a customer migration

- **Plan in conversation first,** and get the plan reviewed by the people who own the system before touching code.
- **Converge on one component,** then migrate onto it, instead of patching every copy.
- **Keep diffs small enough to review.** The agent types fast; correctness and the final review stay with me.

Sujal Sharma · https://sujalsharma.com · http://linkedin.com/in/sharmasujal
