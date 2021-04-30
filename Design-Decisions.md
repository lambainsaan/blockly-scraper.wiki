# Approach

In this wiki I have outlined the considerations that I took as I developed blockly-scraper in the design of the application.

## Considerations

We have thought about three approaches.

* Webapp based model
* Electron based app
* Browser Extension

## Decision

### Webapp based model

This is the one that I really wanted to go with, webapps are easier to use, with no installation and easier to develop for various platforms. But even with the various positives that I have outline there are a few drawbacks that are getting in my way of creating blockly-scraper using webapp formula underneath. And the major drawback is getting hold of a webpage, in simpler terms if I want to simulate clicks on an external page I can't really do that using a webapp. i-frame comes to mind but a lot of website block external websites embedding their website in an external website which might hurt one of the major usecase of simulation of a crawl.

### Electron Based App ✅

Well electron based app is a good candidate, it is filling a lot of checkboxes, it is relatively harder to develop than a webapp but still a lot of useful resources are out there to help while developing one. It shines out as I can access selenium via web drivers and chrome web browser natively with ease which is a key ingredient in solving some of the shortcoming posed by the webapp approach. Packaging and hence installation should be straightforward, on getting started index it has the hardest barrier in terms of downloading and installation. There could be platform issues, I have an Intel Mac I will need help from other people to test it out on other platforms.

### Browser Extension

Installation of extensions is so easy and approachable to a user. But it pose a lot of issues extensions becomes a challenge working with. I have not seen a well designed extension in my life yet, all the extensions struggle with something or the other, I think it will be a lot of hacking around to make things work, and also I would be limited to the API set that a browser provides, which might or might not be sufficient for the use case we are putting forth. But on an overall level I think we will struggle a lot with the extension API rather than getting real work done. Using extension would mean it would mix up a working environment and a personal workspace, there is no way of separating both.


