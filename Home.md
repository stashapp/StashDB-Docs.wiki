# StashDB Contribution Guidelines
**Welcome to the new StashDB Guidelines Wiki!**

We have migrated our loose guidelines from the old Google Doc to this Wiki, with plans for mirroring this language on StashDB itself in the future. If there is any disagreement between the Google Doc's language with the guidelines in this Wiki, always prefer the Wiki. The Google Doc has been deprecated and will see no further updates. This Wiki should be considered your primary resource moving forward instead. It is very much a work in progress at this time so watch for significant updates in the coming days.

***

Most of the Guidelines will be organized under pages for Performers, Scenes, Studios, and Tags. These sections can also be found on the right side of this webpage.

* **[Performers](https://github.com/stashapp/StashBox-Docs/wiki/Performers)**
* **[Scenes](https://github.com/stashapp/StashBox-Docs/wiki/Scenes)**
* **[Studios](https://github.com/stashapp/StashBox-Docs/wiki/Studios)**
* **[Tags](https://github.com/stashapp/StashBox-Docs/wiki/Tags)**

***

# Getting Started: StashDB
The following sections are general advice and explanations for potentially confusing aspects in our database. Because they don't represent explicit decisions concerning database management or curation, they do not require formal approval. Additional **Getting Started** sections specific to [Performers](https://github.com/stashapp/StashBox-Docs/wiki/Performers#getting-started-performers), [Scenes](https://github.com/stashapp/StashBox-Docs/wiki/Scenes#getting-started-scenes), [Studios](https://github.com/stashapp/StashBox-Docs/wiki/Studios#getting-started-studios), and [Tags](https://github.com/stashapp/StashBox-Docs/wiki/Tags#getting-started-tags) can be found on each of their respective pages. The sections below cover broader subjects that are not exclusive to one of those four categories.

* **[What is StashDB?](#what-is-stashdb)**
* **[What Makes StashDB Better?](#what-makes-stashdb-better)**
* **[Joining Our Discord](#joining-our-discord)**
* **[Accessing StashDB](#accessing-stashdb)**
* **[Contributing to StashDB](#contributing-to-stashdb)**
* **[Voting on StashDB](#voting-on-stashdb)**
* **[Asking for Votes](#asking-for-votes)**
* **[Unconfirmed Guidelines](#unconfirmed-guidelines)**
* **[Guideline Proposals](#guideline-proposals)**
* **[Edit Comments](#edit-comments)**
* **[Low Effort Submissions](#low-effort-submissions)**
* **[Backlog Spreadsheet](#backlog-spreadsheet)**
* **[AdBlockers](#adblockers)**

## What is StashDB?
StashDB is our shared public instance of the Stash-Box software. It hosts information about a wide variety of scenes, studios, and performers that can be easily pulled into your own installation of Stash. It does not host any video files or link to any downloads. Very few users will have reason to host or install a Stash-Box instance themselves, so if you're confused by the terminology just focus on [linking StashDB to your local installation of Stash](#accessing-stashdb). Detailed instructions for connecting to StashDB can be found in the pinned messages of our **#stashbox-invites** channel on [Discord](#joining-our-discord).

## What Makes StashDB Better?
StashDB is not the only source of much of its metadata. When filling out information in Stash, you will likely use multiple sources to cover various parts of your collection. Stash has a helpful [repository of scrapers](https://github.com/stashapp/CommunityScrapers) to assist with that. Each source will have its own strengths and weaknesses, just like StashDB. However, the main advantages of using StashDB over similar databases are:
1. **Full continuing integration with Stash.** Stash, Stash-Box, and StashDB are all part of the same shared project. They all enjoy the benefits of parallel development, always keeping each other in mind when creating or updating new features. Updating info in Stash from StashDB should be easier and more versatile than using other sources, just as updating StashDB from within Stash should become more convenient as well.
2. **The ability to match your files with scene entries on StashDB using hashes/fingerprints alone.** With the inclusion of [perceptual hashes](https://hackerfactor.com/blog/index.php%3F/archives/432-Looks-Like-It.html), even files of differing resolutions, encodes, or download sources will often be similar enough to still match with StashDB. In other words, your files and their hashes don't have to be exact matches with the fingerprints on StashDB. Stash will be able to find matches as long as your video _looks just similar enough_ to somebody else's fingerprint submission. This level of fuzzy matching makes our system much more reliable, flexible, and versatile than alternative approaches.

## Joining Our Discord
The Stash Discord server is your best bet for finding help and resources relating to Stash, Stash-Box, and StashDB. You will need to have a Discord account and join our server in order to [access StashDB](#accessing-stashdb). You could create a temporary throwaway account on Discord for this purpose if you'd like. However, if you would like to [contribute more than just hashes to StashDB](#contributing-to-stashdb), you will also be expected to be reachable on Discord. 

[The link to our Discord server can be found here.](https://discord.gg/2TsNFKt)

## Accessing StashDB
You will need to create a StashDB account to access it from within Stash. Instructions for creating an account and connecting it to Stash can only be found in [our Discord server](#joining-our-discord) at this time. Look for the pinned messages in the **#stashbox-invites** channel for detailed instructions.

## Contributing to StashDB
Every StashDB account is able to submit fingerprints/hashes from within the Scene Tagger view of Stash. This does not require any additional permissions. However, if you would like to add or edit performers, scenes, studios, or tags, you will need to be granted additional privileges. Requesting edit access is not difficult. Detailed instructions can be found pinned to the **#stashbox-invites** channel on [Discord](#joining-our-discord). Please note that you will be expected to be reachable on Discord if you become an active contributor on StashDB. This is because there is no messaging or notification system from within StashDB at this time. If we cannot reach you over Discord, your edit rights may be revoked by an admin after repeated violations of our guidelines.

## Voting on StashDB
All edit submissions to StashDB will be subject to approval by the votes of other contributors. Voting rights will be granted automatically once you have 10 submissions approved. Edits considered non-destructive may be approved immediately if they receive three unanimous YES votes. They may also be rejected immediately with three unanimous NO votes. Destructive edits (Merge and Destroy requests, mostly) and non-unanimous vote totals will require a waiting period to pass before it is rejected or approved. This may be 3 days or 7 days, depending on the current vote total. Net totals of 0 votes will still be approved at the end of the waiting period for non-destructive edits but will be rejected for destructive edits. For more details on a particular edit, hovering your cursor over "Voting closes in X days" in the top right corner will show you if it will be rejected or approved with the current vote total as well as the exact day and time the voting period will end.

## Asking for Votes
Typically, asking on Discord for votes to approve your own edit is seen as impolite. Many see it as similar to jumping to the front of the line instead of waiting your turn. There are exceptions to this though. Often edits act as "blockers" to other edits. Maybe someone has a scene they want to add to StashDB, but they need a performer or studio to be approved first before they can be attached to the scene submission. The performer/studio submission is considered a "blocker" to the scene submission, so it would be appropriate to ask in the **#stashbox-general** channel on [Discord](#joining-our-discord) to expedite its approval. In cases like these, longer approval times actually do inconvenience the contributor where waiting on typical edits would not.

## Unconfirmed Guidelines
Early on, many of this Wiki's sections will have this message at the bottom:
> _Unconfirmed guideline, subject to change pending formal approval._

All this means is that the language has not been formally approved by the community in our **#stashbox-guidelines** channel on [Discord](#joining-our-discord) yet. Contributors are still expected to follow these unconfirmed guidelines, but should know that they are subject to change in the near future.

## Guideline Proposals
If you would like to make a change or addition to the guidelines in this Wiki, please ask about your idea in our **#ministry-of-truth** channel on [Discord](#joining-our-discord) first. If your suggestion gains traction there, a formal proposal will need to be approved by the community in the **#stashbox-guidelines** channel. Only users with elevated Discord roles will be able to post proposals there.

## Edit Comments
Regardless of what kind of edit you're submitting, always include in the comment field what you are doing and why. Bigger or more drastic changes will likely require longer comments, but simple changes likely won't need much. Also please remember to note what you are using as the source of your edit when appropriate. These notes will be helpful when considering further edits in addition to justifying your actions now to those who will be voting on it.

## Low Effort Submissions
Submissions of any kind may be rejected if voters deem them to be "low effort" even if it doesn't technically violate any other guidelines and all of its information is correct. "Low effort" submissions appear rushed and often leave out information that is obvious or easily found. The reasoning behind rejection is that "low effort" submissions will take the same amount of time and effort for others to fix (if not more) as it would have taken the original contributor to make a complete submission in the first place. It will also often be faster and easier for the original contributor to cancel and redo their own submission than for somebody else to do it for them. This may change if future software updates make correcting edits more convenient.

"Low effort" submissions should not be confused with small edits, which are of course welcome on StashDB. If you fear that your edit may appear incomplete to others and could be at risk of downvotes as a "low effort" submission, make sure you explain why your edit may look that way (performer not listed anywhere, couldn't find any details/photos for a performer, waiting for another edit to be approved before you can add something, etc.) Voters won't be inclined to downvote if you acknowledge and explain a sparse edit. Also, please see our related policy on [missing scene performers](https://github.com/stashapp/StashBox-Docs/wiki/Scenes#missing-scene-performers).

## Backlog Spreadsheet
Not everything can be fixed directly from StashDB's UI. For these exceptions, we have a spreadsheet hosted on Google Sheets to log corrections until they can be handled at a later date. There are several pages in the backlog, so make sure you find the correct one. Its most common use right now is to log incorrect fingerprints.

[Our backlog spreadsheet can be found here.](https://docs.google.com/spreadsheets/u/0/d/1eiOC-wbqbaK8Zp32hjF8YmaKql_aH-yeGLmvHP1oBKQ/edit)

## AdBlockers
Be sure to disable you browser's ad-blocker for StashDB's domain, or add the domain to the allow/white list. StashDB does not host ads of any kind, but some image URLs will get false-flagged as advertisements and will fail to load. These images will appear to be broken on the webpage.