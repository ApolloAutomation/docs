---
title: Creator Stats (Apollo Automation Pulse)
description: "Show the subscriber, follower, and star counts of up to six of your own YouTube, Bluesky, Mastodon, and GitHub accounts on the panel, with what to type for each, how to get a free YouTube key, and what the panel's messages mean."
---
# Creator Stats (Apollo Automation Pulse)

Creator Stats puts the counts of up to six of your own accounts on the panel, one account at a time: a YouTube channel's subscribers, views, and videos, a Bluesky or Mastodon account's followers and posts, and a GitHub user's followers or a GitHub project's stars and forks. It shows on the main board or in the [second area](../panel-sizes/#the-second-area), whatever team you follow.

Bluesky, Mastodon, and GitHub need no account, sign-up, or key. YouTube needs a free key of your own from Google, which takes a few minutes to make. See [Getting a YouTube key](#getting-a-youtube-key).

![Creator Stats: a YouTube channel's subscribers and views](/assets/m1-pulse-creator-stats-128x64.webp)

*A YouTube channel's card, 128x64. Placeholder accounts and made-up counts. Drawn by the panel's software.*

## Turning it on

On the device page, at the top of **Quick settings**, the **On the panel** row has a button for each display. Tap **Creator Stats**, and the panel shows it at once, with no restart. Tap **Scoreboard** to go back. **Creator Stats card** under the row opens the Creator Stats card and scrolls to it. **Showing** in the Panel card lists **Creator Stats** too.

The **Creator Stats** card, after the NASCAR card, holds its settings. It starts open until you fold it, and the words beside its name say how many accounts it has, like **4 of 6**, and **· on the panel** while it's up.

| Setting | What it does |
| --- | --- |
| The line under the description | What the panel is doing with it: **On the panel now.**, **In the bottom half now.**, **The clock is up for the night hours, and Creator Stats comes back after them.**, **The counts update only while Creator Stats is up.**, or **No accounts yet. Add one below.** |
| **Show now**, **Back to Scoreboard** | Puts Creator Stats on the main board, or the scoreboard back. |
| **Second area**: **Show there** | On two rows of two and three or four panels in a row: puts Creator Stats in the second area while the main board shows something else. |
| **Your accounts** | Each account with its service, its counts, and when the panel last checked it, like **Checked 4 min ago.**, and a line in amber when something's wrong. ▲ and ▼ move it up or down the list, the order the panel shows them in. ✕ removes it. |
| **Add an account** | **Service** and **Account**, then **Add**. See [Adding your accounts](#adding-your-accounts). |
| **YouTube key** | **Key**, with **Save** and **Remove**, and **How to get a free YouTube key**. See [Getting a YouTube key](#getting-a-youtube-key). |

![The Creator Stats card](/assets/m1-pulse-page-creator-stats.png)

*The Creator Stats card with four placeholder accounts, the GitHub one waiting for its first check.*

## Adding your accounts

In the Creator Stats card, under **Add an account**, pick the **Service**, type the account in **Account**, and tap **Add** or press Enter. As you type, the hint under **Account** says how the panel will save it, like **Saves as @apolloautomation on YouTube**, so you can check it before you add it. A link copied from your browser works for every service: the page takes the account out of it.

| Service | Type | It shows |
| --- | --- | --- |
| **YouTube** | Your handle, like `@apolloautomation` (with or without the @), a link to the channel, like `https://www.youtube.com/@apolloautomation`, or the channel's ID, the 24 letters and numbers starting with `UC` after `/channel/` in a link. An old `youtube.com/user/` link works too. | Subscribers, views, and videos |
| **Bluesky** | Your handle, like `name.bsky.social` or `@name.bsky.social`, your own domain if Bluesky shows that as your handle, or a link to your profile, like `https://bsky.app/profile/name.bsky.social`. A name with no dot, like `name`, is saved as `name.bsky.social`. | Followers and posts |
| **Mastodon** | Your full address, like `@name@mastodon.social`, or a link to your profile, like `https://mastodon.social/@name`. | Followers and posts |
| **GitHub** | A user, like `ApolloAutomation`, for their followers and public projects, or a project as `owner/project`, like `ApolloAutomation/gameday-scoreboard-main`, for its stars and forks. A `github.com` link works too, and an organization's page, like `https://github.com/orgs/ApolloAutomation`, adds the organization as a user. | Followers and public projects, or stars and forks |

A few things to know:

- **YouTube**: a handle has 3 to 30 letters, numbers, dots, dashes, or underscores. A `youtube.com/c/` link won't do; open the channel and use its @handle instead.
- **Mastodon**: use the server from your profile link. Some servers give you an address on one name and keep your profile on another, and the panel asks the server named in the address you type. The server has to be one out on the internet: an IP address in any form, a port, or a name only your home network knows, like one ending in `.local` or `.lan`, isn't taken.
- **GitHub**: any user or public project, yours or not. A private project isn't found.

The page refuses what the panel wouldn't take before it sends anything, with a message under the field: what a handle for that service looks like, **… is on the list already.** for an account you've added, or **All 6 are in use. Remove one first.** The same account can't be added twice, whatever its capital letters.

Each account you add is checked once right away, even while Creator Stats isn't on the panel, so its line in the card fills in within a minute or so. If that check gets no answer, the panel tries twice more, waiting a little longer each time. After that, the panel reads it only while Creator Stats is up. See [How often it updates](#how-often-it-updates).

## Getting a YouTube key

YouTube's counts come from the YouTube Data API, which needs a key. The key is free, needs no billing account, and is yours: the panel uses it only to read the channels you list. **How to get a free YouTube key** in the card has the same steps.

1. Open the [Google Cloud console](https://console.cloud.google.com/) and sign in with any Google account. The first time, Google asks you to accept its terms.
2. Make a new project: open the project list at the top of the page, choose **New project**, give it any name, like Pulse, and tap **Create**. Make sure the new project is the one picked at the top.
3. Open **APIs & Services**, then **Library**. Search for **YouTube Data API v3**, open it, and tap **Enable**.
4. Open **APIs & Services**, then **Credentials**. Tap **Create credentials**, then **API key**.
5. Restrict the key to YouTube. Open the new key (or, if Google shows the key's settings as it makes it, stay there). Under **API restrictions**, choose **Restrict key**, tick only **YouTube Data API v3**, and tap **Save**. Leave **Application restrictions** on **None**: the panel sends no website or app name a restriction could check.
6. Copy the key. It starts with `AIza` and is 39 characters long.
7. On the device page, in the Creator Stats card, paste it into **Key** under **YouTube key** and tap **Save**. The field empties, and the line above it says **Saved, ending in** and the key's last 4 characters.

Google can take a few minutes to apply a new key or a new restriction. If the card says something's wrong with the key right after you save it, wait five minutes, then paste the same key and tap **Save** again: saving a key, new or the same, checks every YouTube channel the key's problem held at once. Otherwise the panel waits an hour (10 minutes when the API isn't turned on) before it tries the key again.

Every channel read uses 1 unit of the 10,000 units Google gives a key each day. With six YouTube channels on the panel all day, it uses about 900, so the free quota is plenty. Use a key made only for the panel and keep it limited to YouTube Data API v3, so that if it ever leaks it can do nothing else. **Remove** deletes it from the panel. To stop it working altogether, delete it in the Google Cloud console under **Credentials**.

The page checks a key before it sends it. A key copied with spaces is fine; they're taken out. Pasting something from an OAuth client, like a client ID ending in `.apps.googleusercontent.com` or a secret starting with `GOCSPX-`, says **That's from an OAuth client, not an API key. Make an API key under Create credentials.** Anything else that isn't 39 characters starting with `AIza` says **A YouTube key is 39 letters and numbers starting with AIza. Copy it again from Google Cloud.**

Creator Stats uses YouTube API Services. By adding a YouTube channel you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms), and Google's use of what it receives is covered by the [Google Privacy Policy](https://policies.google.com/privacy). See [Privacy](#privacy).

## What it shows

The panel shows one account at a time, 8 seconds each, in the card's order, and the ticker along the bottom has all of them, like "YouTube @apolloautomation 2.42M subscribers, 123M views, 86 videos | Bluesky example.bsky.social 12.3K followers, 890 posts".

**One account's card.** The service's name along the top, with which account of how many on the right, like "1/4", the handle under it, and the main count in big digits with what it counts under it:

- On a single 64x64 panel, the main count and the next one take turns, 4 seconds each.
- On 128 wide, the main count fills the left and the next one sits on the right, smaller. For a YouTube channel the right takes views and videos in turn.

<div class="grid" markdown>

<figure markdown="span">
![Creator Stats on one 64x64 panel](/assets/m1-pulse-creator-stats-64x64.webp)
<figcaption>One panel, 64x64</figcaption>
</figure>

<figure markdown="span">
![Creator Stats taking each account in turn](/assets/m1-pulse-creator-stats-turns-128x64.gif)
<figcaption>Each account in turn, 128x64, sped up and with the ticker held still</figcaption>
</figure>

</div>

*Placeholder accounts and made-up counts. Drawn by the panel's software.*

**Three and four panels in a row.** With **Nothing** in the second area, the main board lists every account on its own row: the service, the handle, and the first two counts. A blue bar marks the account in turn. On four in a row, that account's card sits on the right panel. With one account, the card shows by itself in the middle.

![Creator Stats across four panels](/assets/m1-pulse-creator-stats-256x64.webp)

*Four panels in a row, 256x64, the Bluesky account in turn.*

**Two rows of two.** With **Full screen** on, the card fills the top and the other accounts are listed under it, the next one first.

![Creator Stats filling a 2x2 panel](/assets/m1-pulse-creator-stats-128x128.webp)

*Full screen, 128x128.*

**How the counts read.** Under 10,000 a count shows whole, like "4,321". From there it's cut to fit, like "12.3K", "2.42M", or "123M", and never rounded up, so a channel at 99,999 subscribers shows "99.9K", not "100K". The device page and its card always have the exact counts. A YouTube channel that hides its subscriber count shows its views first and its videos second, and the card on the device page says so.

**Gray counts** are old: from before a problem, or older than two of the account's usual reads, and at least half an hour. Six GitHub accounts read once an hour, so theirs turn gray only after two hours without a good read. A YouTube channel's counts stop showing a day after its last good read. Bluesky's, Mastodon's, and GitHub's stay, in gray, until the next good read.

With no accounts yet, the panel says **Add channels on the device page**, and the ticker **Creator Stats: add your channels on the device page**.

## When something's wrong

When an account has a problem, its card says so in amber in place of its counts, or keeps its old counts in gray when it has some, with the problem in the ticker. On three and four panels in a row its row has a short word instead. The device page's card has a sentence for each, in amber, with what to do.

| The panel's card says | Row word | What it means | What to do |
| --- | --- | --- | --- |
| **Checking** | Checking | The account hasn't been read yet. | Wait. With Creator Stats off the panel, a new account is read once; after that, only while it's up. |
| **Needs a key / see page** | No key | A YouTube channel, with no key saved. | Save a key. See [Getting a YouTube key](#getting-a-youtube-key). |
| **Key not / accepted** | Bad key | YouTube says the key isn't a real key. | Copy the key again from the Google Cloud console and save it. The panel tries again in an hour, or at once when you save the key, even the same one. |
| **Key / refused** | Refused | YouTube refused the key without saying why. | Check that YouTube Data API v3 is turned on for the key's project. The panel tries again in an hour, or at once when you save the key again. |
| **Turn on the / YouTube API** | API off | YouTube Data API v3 isn't turned on in the key's project. | Turn it on (step 3 above). The panel tries again every 10 minutes, or at once when you save the key again. |
| **Key blocks / YouTube** | Blocked | The key's API restrictions leave out YouTube Data API v3. | Tick YouTube Data API v3 under the key's **API restrictions** (step 5 above). The panel tries again in an hour, or at once when you save the key again. |
| **Daily quota / used up** | No quota | The key has used up its 10,000 units for the day, likely because something else uses it too. | Nothing. The panel tries again after midnight Pacific time, when Google starts the day's quota again. Use a key made only for the panel. |
| **Not found / check name** | Not found | The service has no such channel, account, user, or project, or a Mastodon server sent the panel somewhere else. | Check the spelling, and for Mastodon the server from your profile link. The panel looks again every hour. |
| **Server needs / sign-in** | Sign-in | The Mastodon server only answers apps that sign in, so the panel can't read it. | Nothing the panel can do. |
| **Hourly limit / try later** | Limit | GitHub's hourly limit for your home's internet address is used up. GitHub lets each address make 60 reads an hour without signing in, shared by everything in your home that reads GitHub that way. | Nothing. The panel waits, 15 minutes at first and up to an hour. |
| **Can't reach** and the service | No answer | Three reads in a row failed. A Mastodon server gets a few seconds to answer, so a slow one never holds up the scoreboard. | Check the internet connection. The panel keeps trying, waiting longer between tries, up to an hour. |
| **Check it on / the page** | Check it | An account saved by an earlier version that the panel can't use. | Remove it and add it again. |

![Creator Stats when YouTube doesn't accept the key](/assets/m1-pulse-creator-stats-badkey-128x64.webp)

*A YouTube key the service didn't accept, 128x64.*

A key problem holds every YouTube channel at once, since they share the key. Bluesky, Mastodon, and GitHub go on as usual, and each Mastodon server waits on its own, so one server that's down doesn't hold up the others.

Under **YouTube key**, the line says **No key saved.** (with **YouTube accounts wait for one.** when you've added a channel), **Saved, ending in** and the last 4 characters, or **The saved key isn't one the panel can use. Save it again.**

![Creator Stats accounts with problems](/assets/m1-pulse-page-creator-stats-problems.png)

*Placeholder accounts with problems, and the key how-to open.*

## How often it updates

The panel reads the counts only while Creator Stats is on the main board or in the second area:

| Service | Each account, every |
| --- | --- |
| YouTube | 10 minutes |
| Bluesky | 5 minutes |
| Mastodon | 5 minutes |
| GitHub | 30 minutes, or 10 minutes for each GitHub account on the list when that's longer, like an hour for six, so the panel never makes more than 6 GitHub reads an hour |

Each read asks for one account, and each answer is small, usually a few KB.

While Creator Stats is off the panel, the panel reads nothing for it, with one exception: an account you add, and after you save a new key each YouTube channel, is checked once so the card on the device page can say whether it works. The counts aren't kept through a restart: after one, each account is read again once Creator Stats is back up.

## In the second area

On two rows of two, and three or four panels in a row, pick **Creator Stats** under **Shows** in Quick settings, or tap **Show there** in the Creator Stats card. The right panel of three in a row gets the 64x64 card, and the right two panels of four in a row and the bottom half of two rows of two the 128x64 one. On three or four panels in a row its ticker starts with a small pink figure of a person. See [The second area](../device-page/#the-second-area).

## Night hours and Off or dim

In the [night hours](../brightness-and-clock/#night-hours) the clock takes Creator Stats' place, and the panel stops reading the counts until they end. With the **Idle display** on **Off or dim** and Creator Stats on the main board, the panel stays dark or dim: nothing on Creator Stats lights it. The card says **The panel stays dark while Creator Stats is on the main board: nothing there lights it.**

With [Rotate displays](../device-page/#rotate-displays) on, Creator Stats is skipped with no accounts, or while every account has an error, like a missing YouTube key. Its counts are read on their own schedule, so the rotation never reads GitHub or YouTube more often.

## Privacy

The panel reads only the counts of the accounts you list, from each service's public interface, and sends each service only the account it asks about and the panel's software name and version:

- **YouTube**: YouTube Data API v3 (`youtube.googleapis.com`), with your key. Creator Stats uses YouTube API Services: see the [YouTube Terms of Service](https://www.youtube.com/t/terms) and the [Google Privacy Policy](https://policies.google.com/privacy).
- **Bluesky**: Bluesky's public profile service (`public.api.bsky.app`).
- **Mastodon**: the server in each address you add, like `mastodon.social`.
- **GitHub**: GitHub's public interface (`api.github.com`).

The panel never follows YouTube or a Mastodon server to another address: an answer that points elsewhere counts as a failed read, or for Mastodon as not found. So your key goes only to YouTube, and a Mastodon server can't send the panel to something on your home network.

Like any website, each service sees your home's internet address. Nothing is read from a service you have no account listed for, and nothing at all while Creator Stats is off the panel, apart from the one check after a change.

**Your YouTube key** is kept on the panel. The panel sends it to YouTube only, inside the request rather than in the address, and never back to the device page: the page shows only its last 4 characters, and the panel's log never shows it. But the page sends it to the panel unencrypted, and the panel trusts your home network on purpose, with no password on its device page or its firmware updates, so someone on your home network could get at the key. That's why the page asks for a key made only for the panel and limited to YouTube Data API v3. **Remove** deletes it from the panel, and a [factory reset](../buttons-and-resets/) erases it with everything else.

See the [privacy page](https://apolloautomation.github.io/gameday-scoreboard-main/privacy/) on the Apollo Automation Pulse site for everything else the panel and the device page talk to.

## Not there yet

- Other services, like Instagram, TikTok, Twitch, or X.
- Charts or history: the panel shows only the latest counts.
- Celebrations when a count passes a milestone.
- More than six accounts.
- Home Assistant entities for the counts.
