# Replacing TCL

Most MV sites do not put operators at a command prompt. They put them in a
login program and a menu — CueBic, SB+, or something the site wrote — and TCL
is either hidden or reached only by people who are trusted with it. Sites that
want a command language of their own write one.

MVX is built to be removed from that picture. `mvx` is a shell like any other
program: a prompt, a builtin table, and dispatch. Everything underneath it —
the session, the files, the locks, the transactions, the ability to run a
program — belongs to the runtime, and your program can have it instead.

This page is how.

## The usual way: a BASIC program

A cataloged main program is an executable that owns a session. So the whole of
"replacing TCL" is: **run your program instead of `mvx`.**

```basic
* MENU -- catalog this and run it instead of mvx
COMMON /FILES/ F.ORD, F.CUST
OPEN "ORD"  TO F.ORD  ELSE PRINT "cannot open ORD"  ; STOP
OPEN "CUST" TO F.CUST ELSE PRINT "cannot open CUST" ; STOP

LOOP
   PRINT
   PRINT "  1) Orders   2) Customers   Q) Log off"
   PRINT "  choice: ":
   INPUT CH
UNTIL OCONV(CH, "MCU") = "Q" DO
   BEGIN CASE
      CASE CH = 1 ; EXECUTE "ORDER.ENTRY"
      CASE CH = 2 ; EXECUTE "CUSTOMER.ENQUIRY"
      CASE 1      ; PRINT "  no such option"
   END CASE
REPEAT
```

```sh
mvx -a /srv/acct -c 'CATALOG BP MENU'     # once
cd /srv/acct && MVXACCOUNT=. ./CATALOG/MENU
```

Set that as the operator's login command and they never see a prompt.

## What the session gives you

A verb reached by `EXECUTE` runs **in this process**, at a level on your
session. It gets its own unnamed `COMMON`, its own `STATUS` and its own
`SENTENCE()`, and shares everything the session owns. Three consequences,
and they are the reason this is worth doing:

**Files opened once stay open.** The menu above opens `ORD` and `CUST` at
login and puts them in named `COMMON`. Every option that declares the same
block gets the handles — no `OPEN` anywhere else, and no reopening per screen.

```basic
* ORDER.ENTRY -- no OPEN in it at all
COMMON /FILES/ F.ORD, F.CUST
READ ORDER FROM F.ORD, ID THEN ... 
```

**A transaction can span screens.** Start one in a pre-save, let the operator
work, commit it at the next screen. The transaction belongs to the session,
not to whichever program happens to be running.

```basic
TRANSACTION START ELSE PRINT "cannot start" ; STOP
EXECUTE "TAKE.PAYMENT"          ;* writes inside the transaction
EXECUTE "POST.LEDGER"           ;* and so does this
TRANSACTION COMMIT ELSE PRINT "commit failed"
```

A program reached by `EXECUTE` reports `@TRANSACTION` as 1 and sees what the
caller has already written. **This is not what other MV systems do** — on
jBASE and UniData an `EXECUTE`'d program sits outside the caller's transaction
and reads a stale view, with nothing reported. MVX diverges deliberately; see
`DECISIONS.md`.

**A select list simply persists.** `EXECUTE` a `SELECT`, then `READNEXT` in
the caller — no file is handed sideways between processes, because there is
only one process.

```basic
EXECUTE "SELECT ORD"
LOOP
   READNEXT ID ELSE EXIT
   ...
REPEAT
```

## What you give up

| | |
|---|---|
| the prompt | libedit history, the command stack (`.L`, `.R`, `.X`), `.C` macros |
| `LOGTO` | there is no intrinsic for switching account; a BASIC shell is bound to the one it started in |
| crash isolation | a verb you run in-process can take the session down — there is no forked child between you and it |

The first is usually the point. The second matters only if you are writing a
general command language rather than a menu.

## Surviving an abort

An `ABORT`, or a runtime fault, takes the **calling program** with it. That is
UniData's behaviour and MVX matches it: a program that `EXECUTE`s one that
aborts does not resume either. It is right for ordinary code — work that has
failed half way through should not carry on as though it had not.

A shell is the exception, and says so:

```basic
EXECUTE "PAYMENTS" ON ERROR
   PRINT "that option gave up"      ;* back in the menu loop
END
```

Without the clause the abort passes through, exactly as before. With it, the
menu survives the option.

On UniData there is no equivalent: the abort is caught by TCL, so a site that
removes TCL loses the only thing that was catching one. This is one of the
few places MVX adds rather than matches, and the reason is that MVX means
removing TCL to be a supported thing to do.

A non-zero `STOP` is a status and not an error — `RETURNING` carries it, and
the `ON ERROR` body does not run.

## A shell in C

For a host that is not BASIC — an application server, a terminal
concentrator, something embedding MVX — the surface is five calls.

```c
#include "mvx_runtime.h"
#include <dlfcn.h>

mvx_ctx *ctx = mvx_ctx_create();               /* the session */

for (;;) {
    char *line = your_menu_reads_a_choice();
    char verb[128], path[2048];
    /* your own idea of what an option means, or VOC's: */
    if (mvx_voc_lookup(ctx, verb, path, sizeof path) != 1) continue;

    /* the library suffix first, then the plain path */
    char lp[4200];
    snprintf(lp, sizeof lp, "%s%s", path, LIB_SUFFIX);   /* .so / .dylib */
    void *h = dlopen(lp, RTLD_NOW | RTLD_LOCAL);
    if (!h) h = dlopen(path, RTLD_NOW | RTLD_LOCAL);
    mvx_program_fn fn = (mvx_program_fn)dlsym(h, "mvx_main");

    int aborted = 0;
    int64_t rc = mvx_level_run_at_prompt(ctx, fn, line, &aborted);
    if (aborted) show("that option gave up");   /* you are still here */
}

mvx_ctx_destroy(ctx);                          /* log off */
```

`mvx_level_run_at_prompt` is what makes **you** the abort boundary: it runs a
program at a level and stops an abort there instead of passing it on. That is
the only difference between it and `mvx_level_run`, which is what `EXECUTE`
uses.

`mvx_voc_lookup` is optional. It gives you VOC resolution — the account, then
linked packages, then the system account — but nothing stops a menu from
mapping option 3 to a path of its own.

**Loading a program**: try the platform's library suffix first, then the plain
path. On Linux `CATALOG/<name>` is a small loader and `CATALOG/<name>.so` is
the program; on macOS the one file is both. See [Packages](packages).

## The account

A program takes its account from the working directory, so a login does:

```sh
cd /srv/acct
MVXACCOUNT=. exec ./CATALOG/MENU
```

`mvx -a <dir>` does the same thing before showing its prompt. There is no
LOGIN hook in VOC — the login *is* your program.

## See also

- [TCL and Verbs](tcl) — what `mvx` does, if you want to reproduce part of it
- [Statements](statements) — `EXECUTE`, `TRANSACTION`, `COMMON`
- [Packages](packages) — how a cataloged program is published
