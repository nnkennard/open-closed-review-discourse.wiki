These are questions I sent to Celeste Martinez on the OpenReview team, and their answers:

> One of my students is trying to collect data from as many conferences and workshops as possible. She has been manually collecting the invitation URLs (to use with the get_notes function). Is there a list of these somewhere?

She can do something like this:
`invitations = client.get_invitations(regex='.*/-/(Blind_)?Submission', expired=True)`
which will get her Submission/Blind Submission invitations. I am not sure if this will get her submission invitations for all conferences/workshops we have ever hosted ( I will check), but it's a good place to start.

> Could you share an example of code to retrieve the edit history of a comment?

We don't keep the edit history of comments (or any type of notes except for submission notes)


> Is there any additional information about the reviewers available? For example, one of the years of ICLR had the reviewers report their experience as well. One of the things we're thinking about is reviewer seniority, but any information could be useful

There isn't any other information about reviewers available through OpenReview except for the information they choose to add to their public profile. Sometimes certain conferences will ask for some extra information but I believe it's usually not through OpenReview and it's not information we have or can give away.

> Is there any way to link reviews from the same reviewer on different papers? Would it be possible for the OpenReview team to share this information while maintaining anonymity?

OpenReview can't share this information without authorization from the venue's PCs, since sometimes creating a global anonymous ID might end up giving away the reviewer's identity.