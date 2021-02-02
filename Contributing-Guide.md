If you feel like you want to help us shape Vignette better, then you came to the right place. This guide will walk you through to our dos and don'ts, what you need to run the project and a whole lot more.

## Setting Up

You can start developing where you feel comfortable! Primarily we use Visual Studio 2019 but you can also use Visual Studio Code or other IDEs or editors with similar capabilities. However, this project requires you to have the [.NET 5.0 SDKs](https://dotnet.microsoft.com) installed as a prerequisite.

We rely on GitHub Package Manager to access our [NuGet Packages](https://github.com/orgs/vignette-project/packages?visibility=public). The feed is already provided in the NuGet configuration found in the root of the repository however you cannot access it just yet. You have to provide your GitHub Username and Personal Access Token (ensure that it has `read:packages` scope) in your global NuGet configuration. See this [GitHub Article](https://docs.github.com/en/packages/guides/configuring-dotnet-cli-for-use-with-github-packages).

## Guidelines

While we allow every kind of contributions, we still want to enforce quality and to prevent unnecessary dependencies in our project. Remember the paradigm "Less is More" for this project, because we're going to be using that a lot.

### General

The code style is defined within the `.editorconfig` at the root of this repository. It will automatically be picked up by capable IDEs and be displayed through intellisense and should be followed as-is.

### Language

While we try to be inclusive as possible, there won't be any discussions about the usage of "blacklist" and "whitelist", or something similar because we allow those words as they do not cause any kind of harm anyways. You're a grown up, stop taking things literally, and do some research before you mark something as derogatory or racist. You have no right to speak for  a "oppressed" population if you're not even a member of one.

## Conclusion

I hope this covers almost everything about what you need to keep in mind when contributing to Vignette. If you have any questions, please don't hesitate to reach out to our [Discord](https://discord.gg/3yMf3Y9).

Have fun and code on!