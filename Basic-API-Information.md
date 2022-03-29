LibrePremium offers a vast API, which allows you to fit LibrePremium exactly to your needs.
Unfortunately, most of it is undocumented. If you are clueless about what something does, fill up an issue, I will try to answer it ASAP.

# Obtaining
We are currently on JitPack. Check their [site](https://jitpack.io/#kyngs/LibrePremium/) for further info.
Do not forget to mark the dependency as provided, or compileOnly for Gradle.

# Getting The Instance
You need to get the LibrePremium plugin instance via the platform's plugin manager, the instance will always implement LibrePremiumProvider, which can be used to obtain LibrePremiumPlugin

# Warnings
Under any circumstances, you must use only the **classes from the API package**. The API part will get migrated to a separate dependency in the future.

**If there is a feature that is contained in the implementation, but not in the API. Please open up an issue and we will solve it**