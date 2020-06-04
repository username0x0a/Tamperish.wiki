# A short intro to _Tamperish_

_Tamperish_ is developed to be an easy-to-use user styles & scripts injection tool. It allows you to tamper with web pages using _CSS_ & _JavaScript_ snippets pretty much any way possible.

![Main window of Tamperish](https://i.imgur.com/QOWVhAW.png)

_Tamperish_ attempts to recover most of the customisation abilities formerly provided by _Tampermonkey_ and _Stylish_ extensions, but using a simpler, more strict injection hierarchy.

## Warning on behalf of 3rd-party scripts

If your plan is to use _Tamperish_, be aware of scripts provided on the Internet by 3rd-parties as including these may have unforeseen consequences like data leaking or privacy disruption.

## Before you start

_Tamperish_ is a sandboxed macOS app – that means it only has access to the folder you explicitly pick to work on top.

## Adding Tamper snippets

Adding Tamper files is pretty easy and straightforward.

### Examples

* Specific domain customisations: _Google Search_ uses a *www.google.com* domain, thus to add a Google Search-specific style or script, simply create a folder named `www.google.com` inside the `Tampers` folder. _CSS_ and _JavaScript_ files should be then placed inside that folder.

* TLD customisations: If you want to apply some customisation rules on all `com` domains, simply create a `com` folder inside the `Tampers` folder and add customisation files there.

* Global snippets may be placed directly to the `Tampers` folder.

![Folder structure](https://i.imgur.com/eUSINxe.png)

When you add the Tamper files properly, refreshing the page will immediately apply them.

![Page style snippet example](https://i.imgur.com/5DJSXDD.png)

## Reporting issues

Having any issue, feedback or question, feel free to file an issue on [project's issue tracker on GitHub](https://github.com/username0x0a/Tamperish/issues).