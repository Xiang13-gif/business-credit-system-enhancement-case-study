# CreditFlow BA Toolkit

An interactive commercial lending case study: follow a credit application from intake and evidence checks to approval routing, UAT and the release decision.

**[Open the live demo](https://xiang13-gif.github.io/business-credit-system-enhancement-case-study/)** · [Personal portfolio](https://xiang13-gif.github.io/Xiang13.github.io/) · [Document automation companion](https://github.com/Xiang13-gif/business-document-generation-automation)

> Independent portfolio project with synthetic data. This is not a bank platform, credit policy or production implementation.

## Start here: a three-minute walkthrough

| Step | Try it | What to look for |
| --- | --- | --- |
| 1. Follow a case | [Unified workflow](https://xiang13-gif.github.io/business-credit-system-enhancement-case-study/workflow/) | Change a facility or risk input. See how checklist requirements, blockers and approval routing respond. |
| 2. Test a rule change | [Rule governance](https://xiang13-gif.github.io/business-credit-system-enhancement-case-study/rules/) | Compare rule versions and check the regression evidence needed before a change can be activated. |
| 3. Connect delivery evidence | [UAT](https://xiang13-gif.github.io/business-credit-system-enhancement-case-study/uat/) · [Defects](https://xiang13-gif.github.io/business-credit-system-enhancement-case-study/defects/) · [Release](https://xiang13-gif.github.io/business-credit-system-enhancement-case-study/release/) | See how open defects, retest evidence and residual risk inform a Go / No-Go decision. |

## BA evidence

- [Business problem and success measures](./docs/01-business-problem.md)
- [As-is / to-be process map](./docs/02-as-is-to-be-process.md)
- [Requirements](./docs/04-business-requirements.md) and [approval rules](./docs/06-business-rules-and-approval-matrix.md)
- [UAT test cases](./docs/08-uat-test-cases.md) and [change request log](./docs/09-change-request-log.md)
- [Workflow states and controls](./docs/16-unified-case-workflow.md) and [defect-to-release logic](./docs/17-defect-and-release-control.md)
- [Full document library](./docs/)

The [document automation companion](https://github.com/Xiang13-gif/business-document-generation-automation) shares some modules. Use **this** demo for the complete case lifecycle; use the companion to focus on the memo, checklist and source evidence. They are related demonstrations, not two separate bank deliveries.

## Run locally

Use Node.js 22+ and pnpm 11.7.0. Run `pnpm install --frozen-lockfile`, then `pnpm run dev` and open `http://127.0.0.1:3000`. Run `pnpm run check` for lint, types, business rule tests and production build checks. The repository also includes `pnpm run test:e2e` for browser scenarios.

Built with Next.js, TypeScript, Tailwind CSS and local browser state. Roles, approvals, data and metrics are simulations. The public demo has no production bank connection; illustrative benefit figures are not measured business results. See [references and boundaries](./docs/11-references-and-boundaries.md).
