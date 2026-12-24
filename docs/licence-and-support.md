# Licence and support

Alvie is paid, source-available software. You get all of the source code, but it is not open source: the [LICENSE](../LICENSE) decides what you may do with it. This page explains it in plain English. If this page and the licence ever disagree, the licence wins.

## The short version

| You may | You may not |
|---|---|
| Install and run Alvie on hardware you control, as many instances as you like for the people your edition covers | Share, publish, sell or give away Alvie or its source code |
| Read, audit and change the code for your own use | Run Alvie as a hosted or managed service for other people |
| Rename and restyle your own instances | Distribute a renamed or rebranded copy |
| Write modules, themes and other extensions, and share, publish or sell them | Include Alvie's own code in what you distribute |
| Install and look after Alvie for someone else, for a fee if you like, when they have their own licence | Supply them with your copy of Alvie |
| Keep using the versions you have forever | Remove the copyright notice or the licence |

## Editions

| Edition | Covers |
|---|---|
| Personal (and the Launch price) | One person, any number of their own instances |
| Household | Up to six people who live in the same household, each with their own instances |

Each instance has one owner account. Alvie is not designed to be shared by several people through one instance, and doing so is not supported.

You get the version you download and any later v1.x releases I publish. I build Alvie for my own setup and share updates as I make them, so there's no roadmap and no particular update is promised. The versions you already have stay licensed to you forever.

## Your own modules

Anything you write yourself to extend Alvie is yours: Python modules, themes, MCP servers, Home Assistant automations, scripts, front ends that call Alvie's API.

- **You choose the licence.** Keep it private, publish it as open source, or sell it.
- **It must not contain Alvie.** Your module can depend on Alvie and use its public interfaces (the module registry, the HTTP API, the MCP endpoint) and quote the short excerpts it needs to do that, such as `from app.core.modules import ModuleSpec`. It must not include copies of Alvie's files or substantial parts of its code.
- **Your users need their own licence.** Say so clearly wherever you share or sell your module, for example: "Requires a licensed copy of Alvie."
- **Changes to Alvie itself** (rather than a separate module) can be shared as patches with other licence holders, as long as the patch does not contain substantial parts of Alvie.

Examples:

| Situation | Allowed? |
|---|---|
| Publishing your `bookshelf.py` module on GitHub under the MIT licence | Yes |
| Selling a pack of Home Assistant modules for Alvie on your own website | Yes, if the pack contains only your code |
| A theme marketplace for Alvie CSS themes | Yes |
| A public fork of Alvie with your changes | No: that publishes Alvie's code |
| A "starter kit" that bundles Alvie with your modules | No |
| Posting a patch to another licence holder by email | Yes, if it does not contain substantial parts of Alvie |

## Setting it up for someone else

You can install, configure and maintain Alvie for a friend, a relative or a client, including as a paid service, as long as:

- it runs on hardware they control (their mini PC, their NAS, their own server account), and
- they have bought their own licence (or are covered by your Household edition), and
- they get Alvie from their own purchase, not from your copy.

What you cannot do is run Alvie on your hardware and give other people access to it: that is a hosted service, and it is not allowed under any edition (except for the people in your own Household).

## Renaming and white-labelling

`brand.config.json` lets you change the name, colours and labels of your own instances, so you can call your household's copy whatever you like. You may not distribute a renamed copy, sell Alvie under another name, or present it as your own product.

## Third-party components

Alvie uses open-source libraries. Each keeps its own licence, which applies to that library and comes with it. Nothing in Alvie's licence takes away rights those licences give you.

## Support and warranty

There's no service level agreement. Support is best-effort, by email ([Support](../SUPPORT.md)). Apart from your rights under the law, Alvie comes without warranty, and nothing in the licence affects your statutory rights as a consumer.

## If the licence ends

The licence ends automatically if you break its terms; you must then stop using and delete Alvie. Your own modules stay yours either way.

## Questions

If you want to do something this page does not cover, ask before you do it. Contact details are on [getalvie.com](https://getalvie.com).

## Support

What support your purchase includes and how refunds work are in [SUPPORT.md](../SUPPORT.md). In short: you're buying a complete v1.0 of the assistant I use every day, with no service level agreement; you can have a full refund within 14 days, no questions asked; bug reports with clear steps are welcome; and most problems are covered in [Troubleshooting](troubleshooting.md).
