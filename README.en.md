# cc-usage-bar

A Claude Code plugin that shows your subscription usage in a band above the input box.

![Example band above the input box](public/images/cc-usage-bar-statusline.png)

The image above is an example. The numbers and the project name are placeholders.

## What the band shows

The band has four lines. An item with no value is left out of its line, except the context, which shows `-` when its usage is unknown. Usage, context, and model refresh every minute; the reasoning effort refreshes on each response.

1. **First line: the start folder.** The folder where Claude Code was opened (the project root). Example: `…/example-folder`. It does not change when you `cd` around in the shell. It changes when you use `/cd` inside the session, when the host moves the working directory, or when you move into a worktree.
2. **Second line: the working folder path and the git branch.** Example: `…/example-folder (main*)`. This is the folder the shell is in now. A `*` after the branch means there are uncommitted changes, including untracked files. If the folder is not a git repository, only the path is shown.
3. **Third line: usage.** From left to right:
   - Remaining percentage of the 5-hour limit and the time until it resets
   - Pace: whether the 5-hour limit will run out before it resets at the current rate. `여유` means it will not (Korean for "room"). If it will, the time until it runs out is shown in orange, such as `소진 1:20` ("run out"). The start of the 5-hour window is estimated as five hours before the reset time.
   - Remaining percentage of the weekly limit and its reset time. When less than a day remains, only the time left is shown.
   - Context usage and token count. At 85% or more, a `/compact` hint is appended.
   - Estimated session cost. A `?` is appended if a model with an unknown price was used.
   - Number of running subagents. Omitted when there are none.
   - Model and reasoning effort. Example: `Opus 5.5 · hig` (high is shown as hig)
   - Advisor. Shown only when the advisor was called in the current turn. It does not indicate which model actually answered.
   - If the limit information cannot be read, `한도 정보 없음` ("no limit information") is shown.
4. **Fourth line: next renewal (estimate).** It assumes the subscription renews on the same day of each month as the subscription start date. Annual billing, plan changes, or failed payments can make it differ from the real date. It turns orange when 7 days or fewer remain. Only this one value is read from the account settings file (the subscription start date). It is kept in the plugin state, and only the calculated renewal date is shown.

Colors follow the remaining percentage: 0–32% orange, 33–66% green, 67–100% purple. Context uses the same bands on its remaining share (100 − usage %).

## Notes

- This is an unofficial personal project. It is not made or endorsed by Anthropic.
- The next renewal date is an estimate based on the subscription start date. Annual billing, plan changes, or failed payments can make it differ from the actual date.
- The cost shown is an estimate, not a billed amount.
- Some features may not have been checked on a live screen. Please verify them yourself before relying on them.

## License

The code is licensed under the MIT License. The code repository is currently private.
