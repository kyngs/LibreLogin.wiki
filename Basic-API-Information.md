LibrePremium offers a vast API, which allows you to fit LibrePremium exactly to your needs.
Unfortunately, most of it is undocumented. If you are clueless about what something does, fill up an issue, I will try to answer it ASAP.

# Obtaining
We are currently on JitPack. Check their [site](https://jitpack.io/#kyngs/LibrePremium/) for further info.
Do not forget to mark the dependency as provided, or compileOnly for Gradle.

# Getting The Instance
This is platform-dependent. However, a general rule of thumb is to get the LibrePremium plugin instance via the proxy's plugin manager. It is safe to cast it to LibrePremiumPlugin.

# Warnings
Under any circumstances, you must use only the **classes from the API package**. The API part will get migrated to a separate dependency in the future.

