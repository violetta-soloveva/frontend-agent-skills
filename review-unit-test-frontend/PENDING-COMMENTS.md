# Pending comments

Add the picked comments to the user's **pending** review. Submitting it, with its verdict, belongs to the user.

1. Check that `gh api user` is the user, and that the PR head is still the SHA you reviewed. If it moved, recheck the line numbers.
2. Find their pending review. GitHub allows one per person, so reuse it and leave its comments as they are:

   ```bash
   gh api graphql -f query='{repository(owner:"OWNER",name:"REPO"){pullRequest(number:N){id headRefOid reviews(first:20,states:PENDING){nodes{id author{login} comments(first:100){nodes{path line body}}}}}}}'
   ```

   If there is none, create one. Leaving out `event` keeps it pending:

   ```bash
   gh api graphql -f query='mutation($p:ID!){addPullRequestReview(input:{pullRequestId:$p}){pullRequestReview{id state}}}' -f p=PR_ID
   ```

3. Skip any pick the pending review already covers.
4. Print each target line with `git show <head>:<path>` and check that it is the one you mean. GitHub accepts only lines inside a diff hunk. For a line outside, use the nearest related line in the diff and word the comment to fit it.
5. Add each comment. Single-quote the body so backticks survive:

   ```bash
   gh api graphql -f query='mutation($r:ID!,$p:String!,$l:Int!,$b:String!){addPullRequestReviewThread(input:{pullRequestReviewId:$r,path:$p,line:$l,side:RIGHT,body:$b}){thread{comments(first:1){nodes{state url}}}}}' -f r=REVIEW_ID -f p=PATH -F l=LINE -f b='BODY'
   ```

   Use `side:LEFT` with the old line number for deleted code.

6. Read the review back. Done when every pick is there and the state is still `PENDING`.

Report the links, what you skipped or moved, and that the review is not submitted.
