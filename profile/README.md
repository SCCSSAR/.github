## Santa Clara County Search and Rescue

We build software for search and rescue work, and we publish what we can so other teams can use it too.

SCCSSAR is an all-volunteer search and rescue team in Santa Clara County, California. The code here came out of real callouts. A drone that could not report its position to the mapping software the ground team was already watching. Flight logs that had to be converted and uploaded into CalTopo by hand after every flight. Photo evidence that had to be downloaded one image at a time from CalTopo, with the coordinates typed in from the screen to support investigations. A call-out form retyped into one system after another while someone was missing. A team driving hours to another county's search that needed to know what the last team learned on the ground.

Every tool we can release is **BSD-3-Clause**. Take it, fork it, adapt it to your agency. No attribution ceremony required (but always appreciated!), and nothing to buy from us. Some tools run on services you pay for yourself, so check what each one needs.

### What is here

**[sar-mutual-aid-briefing](https://github.com/SCCSSAR/sar-mutual-aid-briefing)**: The easiest place to start. A Claude Code skill that drafts a one-page field briefing for each day's team on another county's search, from earlier teams' Slack reports, the National Weather Service forecast, road conditions and drive time. It then collects each returning team's debrief, so the next day's brief is better. Your SAR Duty Officer reviews and shares every brief. Here is a [sample brief](https://github.com/SCCSSAR/sar-mutual-aid-briefing/blob/main/examples/sample-briefing.pdf) for a made-up mission. *Needs: a Mac, a paid Claude plan or API billing, Slack and Google Drive. No servers to run.*

**[Dispatch Turbo](https://github.com/SCCSSAR/SAR_dispatch_flow)**: A web app that reads a photographed or PDF call-out form, lets the dispatcher review and correct it, then sends it to Everbridge, Slack, CalTopo and D4H. Dispatch takes under 5 minutes from form to all systems notified. *Needs: your own Google Cloud project and someone comfortable deploying to it, plus accounts for the systems you connect.*

**[caltopo-evidence](https://github.com/SCCSSAR/caltopo-evidence)**: Read-only extraction of photos and their metadata from a CalTopo map, producing a checksummed bundle: the original-resolution images, a CSV report, and an integrity manifest recording where every byte came from.

**[sar-drone-tracker](https://github.com/SCCSSAR/sar-drone-tracker)**: Puts a Skydio X10's live position into CalTopo, so the ground team tracks the aircraft on the same map they already have open. This is the laptop version, a more robust version is coming soon.

**[csv_to_kml](https://github.com/SCCSSAR/csv_to_kml)**: Converts Skydio X10 flight telemetry into KML for import into CalTopo.

More is on the way as each tool gets cleaned up for release.

### Using this in your own team

That is what it is for. A few things worth knowing before you do:

1. **Read the security and privacy notes in each repo before you configure anything.** They document real operational risks, including one case where CalTopo accepts position reports with no authentication at all. Those notes are not boilerplate.
2. **Check what the tool actually touches.** Each repo states which credentials it needs and at what privilege. Grant the minimum.
3. **These are volunteer tools, tested on our equipment and our workflows.** Try them against your own before you rely on them during a callout.

Questions, bug reports and improvements are all welcome as issues or pull requests on the individual repositories.

### Reporting a security issue

Use [GitHub private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) on the affected repository, which keeps the report private until there is a fix. If that is not available to you, email **bill.burns@sccssar.org**. We acknowledge reports within 72 hours.
