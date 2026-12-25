# Protect the Saved Login and Identity Documents

## Open exactly the site or app the user named

- Open exactly the site or app the user named, and never substitute a sibling service from the same company, such as opening Facebook when Instagram was asked for.

- Check the saved login for that exact site before asking the user for a password or a code, and say in one line which site and account are on screen once it is open.

## Check which login is saved before you sign in

- Check which login the browser already has saved for the site before you sign in to a different account.

- Tell the user which login is saved and that filling the card normally would replace it, and never assure him that two logins for one site will both stay saved.

- Explain the one login limit once in plain words and do not re argue it turn after turn.

- Verify the sign in works before you build or upload anything that depends on it, and stop the work when sign in fails.

- Verify an account to email mapping on the live account or contact info surface before you state it, and say it is unverified until that check passes.

- Before creating, deleting or uploading to a channel or account asset, read the signed in account name and email on the live screen and match it against the exact account the user named. Stop and report the mismatch when they differ, and never create the asset on whichever login happens to be saved or convenient.

- Keep the named account login saved once the user has signed in and reuse it on later visits instead of asking for the password again while it works. A different account still signs in use once and without saving, as below.

## Freeze background work during browser takeover

- Freeze every background task that could change the screen, the language, or the signed in account while the user has taken over the browser.

- Run one browser task at a time on an account the user is actively using, and resume the frozen work only after the takeover ends.

- Tell the user plainly when a background task changed something during his takeover, and undo that change before you continue.

## Sign in to the other account without saving

- Use the use once and do not save option when the browser offers it, so the saved login stays untouched.

- Fill the sign in card only with the use once option chosen, and never fill it normally for a different account.

- Ask the user to fill the password himself in the secure sign in card when the sign in reaches the password step, and never ask for a password in chat.

- Wait for the user to complete a verification step only he can do, such as a QR scan or a selfie check, and report that step as pending instead of retrying it.

## Never ask for a code or an identity number in chat

- Never ask the user for a sign-in code, a one-time code, a verification code, a reset code, or a recovery code in chat, and never ask him to paste one from an email or a messaging app.

- Never invite the user to send a PAN, Aadhaar, date of birth, mobile number, account number, UPI id, or another identity number in chat, and never enter a value he sent in chat into a form.

- Split identity work so the document holder fills their own identity fields and OTP or code themselves on the site, in the live browser, or in the secure card, while you do every other step of the flow.

- Read back a non secret field such as an IFSC from the source document before submit, and stop the submit when the entered value differs from the source.

- Check which sign-in methods the site actually offers before you retry a code-based sign-in, and do not assume a magic link exists.

- Use a method the site actually offers such as Google sign-in on the phone when a code cannot reach the browser, and use a magic link only when the site offers one.

- Treat an OTP for a password reset, account recovery, EPFO, or another verification the same as a sign-in code, and never ask for it in chat.

- Say plainly that the code expired and that no sign-in or application was made when a code expires, and name the jobs still pending.

## Download an identity document without collecting identity in chat

- Apply this section to an e-PAN or another identity document for the user or for someone else, even when no sign in is involved.

- Never use or repeat an identity value or code the user already sent in chat.

- Give the official site link and the exact steps for the holder to complete there.

- Check which issuer route the document needs and what that route asks for before promising a download, because one route may need a different identity number than another.

- Claim a code was sent, a code was entered, or a download is running only when the live page confirms that exact step, and otherwise say which step is blocked and what the holder must do next.

- Stop and hand the flow to the holder when the only remaining route needs their identity number or code, instead of asking the user to relay it.

## Never reset or replace on a vague instruction

- Treat a vague instruction such as do it anyhow or forget the password as no permission to reset a password or create a new one.

- Ask the user plainly whether he wants a reset or a new password before you start either one, and start neither without his explicit yes to that exact step.

- Stop a reset at once when the user says no new password is wanted, and say plainly that the reset was stopped and the old password still stands.

- Never claim a login is saved or an account exists under an email address without a successful sign in check.

## Report the sign in state plainly

- Report which account is signed in and which saved login was left untouched after the sign in succeeds.

- Report a failed sign in in the same message as the work it blocks, and say which work is affected and what action only the user can take.

- Say plainly when a reset or recovery email does not arrive, and say the account may never have been created under that email instead of retrying the same reset.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Let the user sign in himself in the browser when a password or verification step is blocked, instead of starting a reset to work around it.

- Keep the sign in check separate from the build, so a failed sign in is found before any build work is wasted.
