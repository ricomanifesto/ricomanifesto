<a href="https://ricomanifesto.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="./chicago-dark.webp"><img alt="Hi, I’m Michael." width="100%" src="./chicago.webp"></picture></a>

<p align="center">
  <a href="https://ricomanifesto.com/">Portfolio</a> ·
  <a href="https://ricomanifesto.com/writing/">Writing</a> ·
  <a href="https://newsletter.ricomanifesto.com/">Newsletter</a> ·
  <a href="https://www.linkedin.com/in/ricomanifesto">LinkedIn</a> ·
  <a href="https://x.com/ricomanifesto">X</a>
</p>

I’m based in Chicago and work on threat intelligence, detection engineering, and incident response.

<a href="https://ricomanifesto.com/projects/sentrysearch/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://ricomanifesto.com/images/SentrySearch-dark-640.webp"><img align="right" width="112" height="70" alt="SentrySearch case study" src="https://ricomanifesto.com/images/SentrySearch-640.webp"></picture></a>

Say I approve a [SentrySearch](https://github.com/ricomanifesto/SentrySearch) report on Monday and rerun the evaluation on Tuesday.

If you ask me whether I’ve reviewed the report, I’ll tell you I have. Then you share your screen, and I’m looking at the results for the first time.

I’d been [saving the approval](https://ricomanifesto.com/writing/what-overwriting-state-hid-in-my-security-tools/) on the report itself. Leaving it there made it look like I’d signed off on Tuesday’s results. Clearing it erased Monday’s review.

I ended up [saving each review](https://github.com/ricomanifesto/SentrySearch/blob/4fb0083a059a321a7a524dac85ab5226dc60fae0/src/storage/report_service.py#L649-L681) with the evaluation it belonged to. [The test](https://github.com/ricomanifesto/SentrySearch/blob/4fb0083a059a321a7a524dac85ab5226dc60fae0/tests/test_report_service.py#L338-L375) checks that Monday’s approval is still there and Tuesday’s results are unreviewed.

I built [SentryDigest](https://sentrydigest.ricomanifesto.com/), [SentryInsight](https://sentryinsight.ricomanifesto.com/), and [GRCInsight](https://grcinsight.ricomanifesto.com/) to spend less time checking websites for security advisories and regulatory changes. It occurred to me that I’d just given myself three more websites to check.

So I put the day’s findings in [one evening email](https://newsletter.ricomanifesto.com/).

Outside of work, I read a lot about geopolitics, security history, and how people make decisions with incomplete information.
