
## Problem

Application worked locally but failed on Vercel.

## Cause

TypeScript strict production build detected:

- Missing exported types
- Incorrect import paths
- Implicit any types
- Untyped project data

## Fixes

- Exported SectionTitleProps
- Added Project interface
- Typed ProjectCard props
- Typed projects constant
- Fixed ButtonProps imports

## Lesson Learned

Always run:

npm run build

before pushing to GitHub or deploying.

Production builds catch issues that local development may not show.