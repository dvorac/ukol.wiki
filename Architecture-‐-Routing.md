⚠️ This is a research and design task, with optional follow-up tasks to actually implement

## Summary

I should put down documentation about which routing framework is best for my needs here, and compare and contrast the most popular available frameworks.

I also want to record and summarize that research in a document in the Wiki for this project, so I can share or prove that out later.

## Major Frameworks

- [Tanstack Router](https://tanstack.com/router/latest)
- [React Router](https://reactrouter.com/)
- [Next.js](https://nextjs.org/)
- ~~[Remix](https://remix.run/)~~ (deprecated in favor of React Router)

### Tanstack

TanStack Router is not a "framework" in the traditional sense, since it doesn't address a few other common full-stack concerns. However TanStack Router has been designed to be upgradable to a full-stack framework when used in conjunction with other tools that address bundling, deployments, and server-side-specific functionality.

### Next.js

Widely regarded as the de facto framework for starting a new React project, it’s laser focused on performance, workflow, and bleeding edge technology. Its APIs and abstractions are powerful, but can sometimes come across as non-standard. Its extremely fast growth and adoption in the industry has resulted in a featured packed experience, but not at the expense of feeling overwhelming and sometimes bloated.

### React Router

A full-stack framework based on the historically successful React Router offers a similarly powerful developer and user experience, with APIs and vision based firmly on web standards like Request/Response and a focus on running anywhere JS can run. Many of its APIs and abstractions are wonderfully designed and were inspiration for more than a few TanStack Router APIs. That said, its rigid design, bolted-on type safety and sometimes strict over-adherence to platform APIs can leave some developers wanting more.

## Comparison

|    | Tanstack | React Router | Next.js |
| --- | --- | --- | --- |
| Already Installed  | ✅ | ❌ | ❌ |
| Does Not require refactoring | ✅ | ✅ | ❌ |
| Supports type-safe navigation | ✅ | ✅ | ⚠️ N/A. only supports file-system routing |
| File system routing | ✅ | ⚠️ yes, with the `@react-router/fs-routes` package | ✅ |
| Code-based routing | ⚠️ yes, but not recommended | ✅ | ❌ |

## Commentary

`Next.js` seems like a popular, simple framework to build an app on, and I'm excited to try it... _in another project_. For my purposes here with **ukol**, I don't think it will be a fit for the time being.

`React Router` is well-known an industry-standard. However, it seems to have no compelling features better than `Tanstack`, and I would like to try a file-system-based routing solution for this project.