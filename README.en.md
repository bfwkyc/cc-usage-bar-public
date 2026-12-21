# cc-usage-bar

A Claude Code plugin that shows your subscription usage in a band above the input box.

![Example band above the input box](public/images/cc-usage-bar-statusline.png)

The image above is an example. The numbers and the project name are placeholders.

- Remaining percentage for the 5-hour and weekly limits
- Pace of the 5-hour limit (whether it would run out before the reset at the current rate)
- Context usage, estimated session cost, model, reasoning effort, and whether the advisor was used
- Git branch and change marker of the working folder, and the number of running subagents
- Estimated next subscription renewal date

## Notes

- This is an unofficial personal project. It is not made or endorsed by Anthropic.
- The next renewal date is an estimate based on the subscription start date. Annual billing, plan changes, or failed payments can make it differ from the actual date.
- The cost shown is an estimate, not a billed amount.
- Some features may not have been checked on a live screen. Please verify them yourself before relying on them.

## License

The code is licensed under the MIT License. The code repository is currently private.
