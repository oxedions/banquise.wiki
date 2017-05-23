# FAQ

**Why is Banquise using Salt Stack, and not another deployment tool?**

Salt Stack was choosen after testing all opensources deployment solutions, because it was the only tool powerfull and flexible enough to handle something like Banquise. Many other tools are great, but only Salt currently allows such advanced manipulation of data and data structure.

**There is no High Availability or Failover, do you plan to add it?**

Yes. Major projects are HA, Failover and Multi-Islands. However, choice was made to first consolidate the Standalone version before developing the others.

**Salt Stack is compatible with many Linux distributions, but not Banquise. Is it planed also?**

Yes. First one should be Debian/Ubuntu compatibility. Development should start after Alpha 3.1 is released.

**Is there a way to use OpenHPC rpm into Banquise?**

Yes, you just need to develop a simple state that add this repository. If enough people need it, it will be added into main part of Banquise.