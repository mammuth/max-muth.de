+++
date = '2017-07-19'
title = 'Auto-delete files in a directory after a certain time in Nextcloud'
description = 'Make Nextcloud delete files in a folder automatically after a set time, using the Retention and Automated Tagging apps. Handy for temp files and public file drops.'
author = "Max Muth"
tags = ['self-hosting', 'nextcloud', 'archive']
+++

{{< archived note="Written for Nextcloud 12. The apps still exist, but the admin UI (Admin > Workflow / Flow) looks different today." >}}

I found myself in the position that I have "temporary" files which I upload to my Nextcloud instance that I actually don't want to stay forever (slowly eating up my storage). Reasons for this might be files I only need for a couple of days / weeks. Or large files I want to send others and I don't need the files anymore in the cloud once the receiver downloaded them.

So what I did was creating a directory called `/tmp` which contained such files and I sporadically went in there and bulk-deleted everything I didn't need anymore. This is a bit tedious and should be automated!

There is actually an [open issue at the retention app's GitHub](https://github.com/nextcloud/files_retention/issues/7) repository, however it doesn't look like there is any work done yet. So we need to help ourselves with a workaround.

**With Nextcloud we can have files in a given directory be automatically deleted after a certain time!** Let's check this out!

## How to auto-delete files in a folder with Nextcloud

### TL;DR:

We want files inside a certain Nextcloud directory (let's call it `/tmp`) to be automatically deleted 14 days after their creation date.

1. Install [Automated Tagging](https://apps.nextcloud.com/apps/files_automatedtagging) and [Retention](https://apps.nextcloud.com/apps/files_retention) app.
2. Create a *retention-parent* tag and tag the `/tmp` directory with it.
3. Create tags like *auto-delete-two-weeks* and use those for the retention settings (Admin > Workflow > File retention)
4. Create an automated tagging rule which tags files with e.g. *auto-delete-two-weeks*. As a condition choose that they must be tagged with *retention-parent* (files created inside the `/tmp` directory will have this *retention-parent* tag).
5. Test it by uploading a file to `/tmp` and check whether *auto-delete-two-weeks* has been attached to it.
6. Profit

### Detailed Tutorial:

First we install the two apps which are needed for our workaround:

- [Files automated tagging](https://apps.nextcloud.com/apps/files_automatedtagging)
- [Retention](https://apps.nextcloud.com/apps/files_retention)

The apps can be installed by going to the apps view of your Nextcloud instance and searching for them in the organization and tools categories. Click enable for both.

Next, we create the following labels via Admin > Workflow:

- retention-parent
- auto-delete-one-week
- auto-delete-one-month
- (and others if you want to manually add those labels to files which should be automatically deleted in the future)

We now insert the desired labels (*auto-delete-one-[week,month]*) into the file retention settings (also in the workflow tab) and set the corresponding retention times as seen in the screenshot below. The retention-parent tag must not have any retention time!

![File retention settings](Screen-Shot-2017-07-19-at-13.10.06.png)

So let's get to the step where we make Nextcloud attach the auto-delete-one-month tag automatically to files in a desired directory like `/tmp`.

We therefore use the *Files automated tagging* app and configure it as seen in the next screenshot. The condition is that the file is tagged with the *retention-parent* tag. Note that files which are uploaded to a directory with this label also have this tag!

![Automated tagging rule](Screen-Shot-2017-07-19-at-10.58.16.png)

The last step is to tag the `/tmp` directory with the *retention-parent* tag.

We can now test the setup by uploading a file into the `/tmp` directory. When opening the details sidebar of the file we should see that the tag *auto-delete-one-month* has been added to the file's list of tags. This makes the retention app remove the file in one month.

### Use this for a public file drop

Another use case I'm using this for is my public upload directory. I have a shortlink to a publicly shared folder in Nextcloud with the "file drop" sharing settings. When files are uploaded I normally move them to other folders, download them etc. So I don't need the uploaded files forever.

With the above trick I can auto-delete files in my public upload directory after some months.
