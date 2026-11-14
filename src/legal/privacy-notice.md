# Sermount Privacy Notice

Version 1.0, November 14, 2026. Earlier versions will be linked here when this notice changes.

Sermount is operated by **Victoreels Media, LLC**, a Georgia limited liability company doing business as Sermount.
Privacy questions and requests: **sermountapp@gmail.com**
Mail: **Canton, Georgia, USA. Write to the email above and we will give you a postal address if you need one.**

---

## The short version

A few things are worth saying plainly before the detail:

- **Your church's sermons serve only your church.** Your sermons make your own speakers' profiles better, and nothing else. We never combine one church's content with another's, and we never use it to improve output for anyone else.
- **We do not train AI models on your content**, and neither do the AI providers we use.
- **We do not sell your data**, and we run no advertising.
- **You can delete a sermon, a speaker, or your whole account** at any time. Deleted content is gone within 30 days of the account closing, plus a short backup window.
- **Sermount's operator can see your content.** One person runs Sermount today and can access any church's data to run the service and provide support. We think you should know that.

| What | Examples | Why we have it |
|---|---|---|
| Account information | Name, email, church name, login details | To run your account and contact you |
| Sermon content | Audio files, subtitle files, YouTube links, transcripts, generated text, rendered clips, speaker profiles | To provide the service |
| Technical information | IP address, browser, pages visited, error reports | To keep the service working and secure |
| YouTube connection | Access tokens, channel identity | Only if you connect your channel |

## Three kinds of people

Sermount touches three groups, and only the first one ever creates an account.

**Church administrators and team members.** You sign up, upload sermons, and use the output. We collect your account information and how you use Sermount.

**Speakers.** Pastors and guest preachers whose sermons are processed. Sermount builds an internal profile of each speaker's preaching style. The section "Speaker profiles" below explains exactly what that is. Speakers do not need an account, and your church confirms their agreement before processing their sermons.

**People mentioned in sermons.** Congregants, families, and others named in prayer requests, stories, and announcements. Sermount does not collect anything about them directly, but their names and situations can appear in transcripts and generated text. The church controls that content and can edit or delete it. If you are one of these people and want something removed, contact the church first. It can act immediately. You can also contact us and we will work with the church.

## What we collect

**Information you give us.** Your name, email address, church name and location, password (stored hashed), and the sermon recordings, subtitle files, video links, titles, dates, and speaker names you enter.

**Content we generate for you.** Transcripts, word-level timing data, summaries, quotes, scripture references, discussion material, social post text, search indexes, speaker profiles, and the short video or audio clips you choose to render, all derived from your sermons.

**Information collected automatically.** IP address, browser type, the pages you visit within Sermount, timestamps, and error reports when something breaks. Sermount uses only the cookies needed to keep you logged in and keep the app secure. There are no advertising cookies, no analytics trackers, and no tracking pixels.

**If you connect a YouTube channel.** See the Google section below.

## How we use it

- To provide Sermount to your church: storing, transcribing, generating, indexing, and displaying your content back to your church's users.
- To run your account, send you service emails, and answer support requests.
- To keep the service secure and fix problems.
- To understand, in aggregate and without content, how the service is used (for example, how many sermons were processed this week).

We do not use your content for advertising, for training AI models, or for building anything for other customers.

## Speaker profiles

To make output sound like the preacher, Sermount builds an internal profile of each speaker from that speaker's own sermons at your church. It is a written description of preaching style: characteristic phrases, recurring themes, tone, sentence patterns, and how the speaker tends to open, teach, and close. It updates automatically each time a new sermon by that speaker is processed, and grows more accurate over time.

What it is not: a voice clone, an audio fingerprint, a recording, or a judgment about the speaker's doctrine or ability.

Who sees it: nobody. It is not displayed to the public or to your church's users. It is Sermount's confidential working data, used only to shape output for your church. Your church's administrator sees the speaker's name, role, display preferences, and a general indicator of how developed the profile is.

Where it lives: with your church's account only. If the same person preaches at another church that uses Sermount, that church builds its own separate profile. Profiles never move between churches.

Control: your church's administrator can archive a speaker (the profile is suspended and no longer used) or delete a speaker (the profile is removed). A speaker who wants either done asks the church.

## Who processes your data for us

We use a small number of service providers. Each processes data only on our instructions and only to provide its part of the service.

| Provider | What it does | What it receives |
|---|---|---|
| Anthropic | Generates summaries, quotes, discussion material, social text, and speaker profiles | Transcript text and existing profile text |
| OpenAI | Transcribes audio (Whisper) and creates search indexes (embeddings). OpenAI keeps abuse-monitoring logs of API requests for up to 30 days, then deletes them | Audio and transcript text |
| Supabase | Database and file storage, with daily backups | All account and content data |
| Render | Hosts the application | All data in transit through the app |
| Resend | Sends service emails | Your email address and message content |
| Sentry | Collects error reports when something breaks | Technical details of the error. Personal data is switched off at the source, URLs are scrubbed of tokens, and request bodies are not sent |
| Static ISP proxy provider | Retrieves audio, and the clip ranges you select, from YouTube links on your behalf | The YouTube URL only |
| Google (YouTube) | Channel connection, if you choose to connect one | See the Google section |
| RunPod | Two jobs on a rented GPU server. (1) Word-level timing alignment, run after your sermon's content is finished: the worker downloads the audio, aligns the words, returns the timings, and deletes its copy. (2) Clip rendering, only when you click Generate: the worker fetches just the range you selected (from your YouTube link, or your uploaded audio), adds captions if you asked for them, uploads the finished file to our storage, and deletes its copy. Neither worker keeps files or logs words. RunPod's platform keeps the job result for about 30 minutes after completion, and deletes the job itself, including its request, within 24 hours | Alignment: sermon audio by a short-lived link (expires within two hours) and the word list. Clip rendering: the YouTube link or a short-lived audio link, the selected time range, the caption words for that range, and a short-lived upload link, for the duration of the job |
| Web3Forms | Receives the beta-interest and contact forms submitted on sermount.com and emails them to us | The name, email, church name and message you type into those forms. Nothing from inside the app. Web3Forms keeps a copy of submissions for up to three years under its own terms |
| Stripe | Payment processing, **not active during the free beta** | Billing details, when paid plans begin |

Both Anthropic and OpenAI state in their API terms that customer data sent through the API is not used to train their models. We rely on those terms and hold them to it. We last checked both vendors' published terms on November 13, 2026.

We will update this table before adding a provider that handles your content.

## If you connect a YouTube channel

Connecting is optional. If you do, we ask Google for permission to view your channel and its videos. Today Sermount uses this connection only to confirm which channel is connected and show it on your settings page. Sermount does not post to, edit, or delete anything on your channel. If we add features that use the connection (for example, importing sermons straight from your channel), we will update this notice first.

We store the access and refresh tokens Google gives us so that you do not have to reconnect every time. You can disconnect at any time from Sermount's settings page or from your Google account permissions, and we delete the tokens when you do.

Sermount's use of information received from Google APIs follows the Google API Services User Data Policy, including its Limited Use requirements. We do not use Google user data for advertising, do not sell it, and do not let humans read it except with your permission, for security, or as required by law.

## Scripture

Sermount does not look up or insert Bible text from any Bible publisher. Scripture that appears in a transcript is what the speaker said, as transcribed. Scripture in generated material is either those transcribed words or a reference followed by a paraphrase grounded in the sermon. Bible translations are copyrighted by their publishers; when your church publishes material that quotes a translation, your church is responsible for that translation's usage terms.

## How long we keep things

| Data | Kept for |
|---|---|
| Sermon audio, transcripts, generated content, speaker profiles | While your account is active |
| Sermon audio after a paid subscription lapses | 30 days, then deleted (transcripts and generated content are kept) |
| Rendered clips | 30 days from rendering, then deleted; you can render the clip again at any time |
| Temporary copy of the source range used to render a clip | 7 days, then deleted |
| After your account closes | 30 days for you to export, then deleted |
| Account information | While your account is active, then deleted with the content |
| Technical logs and error reports | Up to 90 days |
| YouTube tokens | Until you disconnect, or your account closes |
| Database backups | Rolling 7 days, held by our database provider |

Deletion is reviewed and approved by a person before it runs, so it can take a few days beyond the dates above. Backup copies expire within seven days of deletion.

Deleting a single sermon or speaker takes effect immediately.

## Your choices and rights

You can:

- **See and correct** your account information in Sermount's settings.
- **Edit** any transcript or generated text.
- **Delete** any sermon or speaker yourself, immediately.
- **Export** individual sermons as PDF or Word files, and a transcript as a subtitle or text file. For a full copy of your church's data, email us.
- **Close** your church's account and have everything deleted.
- **Ask us anything** about how your data is handled.

Email requests to **sermountapp@gmail.com**. If you are making a request under a specific state or country privacy law, put the state or country in the subject line. We will confirm who you are before acting on a request about an account. We will respond within 30 days.

Speakers and people mentioned in sermons: contact the church first, since it controls the content and can act immediately. If that does not resolve it, contact us.

## Security

Data is encrypted in transit and at rest. Access to production systems is limited to Sermount's operator. Passwords are stored hashed. Error reports are scrubbed of tokens and do not include request contents.

No system is perfectly secure. If we learn of a breach affecting your church's data, we will notify your church's administrator by email without undue delay and as required by applicable law, and tell you what happened and what we are doing about it.

## Where data is stored

Sermount's providers store data in the United States. The beta is open to churches in the United States. If your church is elsewhere, talk to us before joining.

## Children

Sermount is for church organizations and their adult staff and volunteers. It is not directed at anyone under 18 and we do not knowingly collect account information from anyone under 18. Sermons may mention minors; that content is controlled by the church as described above.

## Changes to this notice

When this notice changes, we will post the new version here with a new date and email your church's administrator if the change affects how content is handled. Earlier versions will stay linked here.

## Contact

Victoreels Media, LLC, doing business as Sermount
Canton, Georgia, USA
sermountapp@gmail.com
