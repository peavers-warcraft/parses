# parses

Desktop client for **[parses.gg](https://parses.gg)** — an open combat-log
platform for World of Warcraft.

It watches a live session, cuts the combat log into one segment per fight, and
uploads each one as it happens.

## Download

Grab the latest installer from [Releases](https://github.com/peavers-warcraft/parses/releases/latest).

The build is not code-signed yet, so Windows SmartScreen will warn you the first
time you run it: choose **More info**, then **Run anyway**. It updates itself
after that.

## Before you raid

Turn on **advanced combat logging** — the client will tell you if it is off.
Without it the log carries no gear, talents or stats, which is most of what
makes a report worth reading.

## Why this exists

Warcraft Logs and Archon treat the community's uploads as their property. The
bet here is that the data belongs to the people who recorded it: open database
dumps, no key required to use your own logs, and no gate between a raider and
the record of what their guild did on Tuesday.

Your uploads are private to you by default.

Two things fall out of pooling the data that no siloed log site can do. Reports
show how many people independently recorded a pull, and where those recordings
disagree, that disagreement is arithmetic rather than suspicion — which is a far
better answer to log editing than trusting a single file.

This repository holds the downloads. The source lives in a private repo for now.
