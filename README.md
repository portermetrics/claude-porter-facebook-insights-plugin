# Facebook Insights by Porter Metrics

Find out what works on your Facebook Page. Claude ranks posts by reach and engagement, explains changes and helps you publish the next one.

## What you can ask

- "Which posts reached the most people last month?"
- "Why did my Page reach go down?"
- "Compare videos with photos."
- "How many followers did we gain this quarter?"
- "Publish this text on my Page."
- "Connect my Facebook Page."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `top-posts` and `best-format`.
- **Skills:** facebook page reporting, facebook page audit and facebook page publishing and comments, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `social-media-content-brief-writer`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses Meta's official Pages API with the access you grant when you sign in. Through it, Claude can:

- **Read** Pages, posts, comments and insights.
- **Create** posts, photos, videos and comments.
- **Change** the text of posts and comments.
- **Delete** posts and comments. Deleting cannot be undone.
- **Publish** to your Page, where your followers see it, the posts and messages you approve.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-facebook-insights --marketplace portermetrics/claude-porter-facebook-insights-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the Facebook Page you want to use.

Support: support@portermetrics.com
