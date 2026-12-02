# webpage-previews

Previews of pull requests to [fortran-lang/webpage](https://github.com/fortran-lang/webpage),
the source of <https://fortran-lang.org>.

The English pages of each pull request are published at
`https://fortran-lang.github.io/webpage-previews/pr/<number>/`,
and a comment with the link is posted on the pull request.
The preview is updated with every new commit to the pull request.

Everything in `pr/` is generated, so do not edit it by hand:

- The `deploy_preview.yml` workflow in fortran-lang/webpage pushes each preview here.
  It uses a deploy key of this repository with write access,
  whose private key is the `PREVIEWS_DEPLOY_KEY` secret of the `previews` environment in fortran-lang/webpage.
- The `cleanup.yml` workflow in this repository runs daily and removes the previews of closed pull requests.

The previews are served from this repository rather than from fortran-lang.org,
so that the code of a pull request can never run on fortran-lang.org itself.
