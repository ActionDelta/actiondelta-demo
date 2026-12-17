# ActionDelta demo

This repository is a controlled demonstration of ActionDelta. The open pull request intentionally adds workflow configuration risks so the ActionDelta check can show its annotations and job summary. The fixture workflow has `if: false`, so it never executes, even if merged.

The check runs on every pull request and reports only new findings in changed workflow files.

The demo workflows are fixtures, not production guidance. Do not copy `.github/workflows/demo.yml` into a real project.

The findings intentionally introduced by the demo PR are `trigger.pull-request-target`, `permissions.write-all`, and `action.mutable-ref`.

See the [ActionDelta project](https://github.com/ActionDelta/ActionDelta) for the action and its rules.
