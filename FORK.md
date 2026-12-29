# Studio fork of oMLX

The `studio` branch is the latest oMLX release plus patches that upstream has not merged yet. Everything else is [jundot/omlx](https://github.com/jundot/omlx).

| Patch | Upstream | Drop it when |
| --- | --- | --- |
| Mistral 5 Nano GGUFs on Splash 1.9.3, by @dima6312 | [#7185](https://github.com/jundot/omlx/pull/7185), merged after 0.8.9 | the next release |
| Mistral 5 Nano MLX checkpoints on Splash 1.9.3, by @DominicVonk | [#7207](https://github.com/jundot/omlx/pull/7207), open | that PR is in a release |

Once both are in a release, go back to `jundot/omlx/omlx` and delete this fork. #6806 was dropped on 29 December 2026: upstream closed it because it can lose tool calls, for example `write_file` calls whose content mentions `<tool_call>`.

## Install

First run `brew uninstall omlx` and `brew untap jundot/omlx` if it came from there: with both taps, Homebrew refuses the short name `omlx`. Settings in `~/.omlx` stay.

```sh
brew tap pandysp/omlx https://github.com/pandysp/omlx
brew trust pandysp/omlx
brew install pandysp/omlx/omlx
```

## Move to a new oMLX release

```sh
git fetch upstream --tags
git rebase --onto vNEW vOLD studio   # drop merged patches; take Formula/omlx.rb from upstream main, its tags lag behind
python -m pytest tests/test_splash_engine.py tests/test_tool_calling.py
git tag vNEW-studio.1 && git push --force-with-lease origin studio vNEW-studio.1
```

Then put the tarball's SHA-256 into `Formula/omlx.rb` and push again. If no patch is left, go back to `jundot/omlx/omlx`.
