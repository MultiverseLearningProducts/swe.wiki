# Background
Recent experience teaching Bootcamp showed that it is necessary to adapt learning content dependent on the cohort being taught. 

Idea is to have a 'text' book, broken down into discrete Modules/Topics which the coach can reference/pull into content for a teaching day/week. For example (based on the BootCamp & in no particular order):

<pre>
Topic 1 - UML
    -> 1.1 Sequence diagrams
    -> 1.2 Use Case diagrams
Topic 2 - Test Driven Development
Topic 3 - SQL
    -> 1.1 Basic commands
Topic 4 - ...</pre>

Then, coach A's lesson plan could be **customised** dependent on the cohort and generated prior to / during teaching:

<pre>Coach A's Lesson Plan
Week 2 Day 1 -> Topic 3 1.1
...
</pre>

# Definitions
<pre>Module contains 1..* Topics
Topic contains 1..* Assignments</pre>

## Modules
All modules end with a summative assessment.

For complete list see https://docs.google.com/presentation/d/1QxSgtUJy9tuR9-kcHTl2NyA5gIoE99cNV8RMkG2s2ns/edit#slide=id.gbe33387333_0_0

* Bootcamp (rename)
* Designing and Optimising User Interfaces
* Rest API
* Going Live! Deployment and Maintenance
* Web Application Security
* Introduction to JavaScript

## Topics
e.g. 
* SQL (# topics e.g. CRUD/join, each have assignments - I/we/you)
* OAuth
* Basic Auth

## Lesson
A lesson must have:
* contents
* suggested time allocation
* learning objectives
* pre-requisites (including materials needed?)
* link to associated videos to help reinforce learning (multi-sensory teaching)
* summary / key vocabulary / cheat sheet?
* a multiple choice quiz to check learning
* coach notes? (need to decide on format)
* a pre-recorded lesson with subtitles/audiotranscript

Question: some of my lessons were small setup tasks e.g. installing node, installing UML plugin to JSCode, do we count these as lessons or something else?

## Lesson Plan (what you personally cover)
* Timings
* Which Topics/Assigments

## Assignment
An assignment must be:
* differentiated for higher/lower abilities
* have assessment guidelines 
* have a link to a sample solution / starter
* have suggested time allocation
..

# General non-functional requirements
* icons / pictures must come from non-copyrighted sources (or paid for content)
* all content must be accessible to users using screen readers / other visual impairments
* the Table of Contents must be easy to navigate
* a consistent tone of voice/writing style must carry through (first/3rd person etc)
* all content must follow a review/approval process
* all source content must be secured using 2FA
* curriculum content access controlled to avoid competitors accessing?
