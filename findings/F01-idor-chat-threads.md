# F01: IDOR on chat threads

![Severity](https://img.shields.io/badge/Severity-High-FF5A36?style=flat-square) ![Status](https://img.shields.io/badge/Status-Fixed-2EA8E6?style=flat-square)

**Category:** OWASP API1:2023 Broken Object Level Authorization / A01 Broken Access Control

## Affected operations
Read (GET), export, post to and delete a chat thread by ID.

## Summary
An authenticated user who knew another user's thread ID could read, export, write to and delete that thread. The thread list itself did not expose other users' threads.

## Proof: before
User A receives 200 on all four operations against User B's thread.

![Before fix](../assets/screenshots/idor-before.png)

## Root cause
`getThread`, `exportThread`, `deleteThread` and `prepareChat` (which handles posting) looked threads up by `id` alone. The signed-in user's ID was never part of the query.

## Fix
Every lookup now includes the user ID that `requireAuth` takes from the verified JWT. Excerpts:

```diff
  // getThread and exportThread
- const thread = await prisma.chatThread.findUnique({
-   where: { id: req.params.id },
+ const thread = await prisma.chatThread.findFirst({
+   where: { id: req.params.id, userId: req.userId },
    include: { messages: { orderBy: { createdAt: "asc" } } },
  });

  // deleteThread
- const thread = await prisma.chatThread.findUnique({
-   where: { id: req.params.id },
-   select: { id: true },
- });
- if (!thread) return res.status(404).json({ error: "Thread not found." });
- await prisma.chatThread.delete({ where: { id: thread.id } });
- res.json({ deleted: thread.id });
+ const result = await prisma.chatThread.deleteMany({
+   where: { id: req.params.id, userId: req.userId },
+ });
+ if (result.count === 0) return res.status(404).json({ error: "Thread not found." });
+ res.json({ deleted: req.params.id });

  // prepareChat
- thread = await prisma.chatThread.findFirst({ where: { id: threadId } });
+ thread = await prisma.chatThread.findFirst({ where: { id: threadId, userId } });
+ if (!thread) return { blocked: "Thread not found.", status: 404 };
```

## Future hardening
- Prisma ignores a filter whose value is `undefined`, so reject the request if the user ID is missing.
- The thread handlers return `error.message` on a 500. Return a generic message and log the detail on the server.

## Retest

| Check | Result |
|---|---|
| GET / EXPORT / POST / DELETE another user's thread | 404 |
| Valid token on an existing thread | 200 |
| Token with a middle signature character changed, same thread | 401 `Invalid or expired token` |
| Missing token | 401 |
| Other user's thread absent from list | Pass |

![After fix](../assets/screenshots/idor-after.png)
