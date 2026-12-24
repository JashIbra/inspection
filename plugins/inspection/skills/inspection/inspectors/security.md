# Inspector of security

Answers for what a hostile or careless actor can do: every entry point checks who is calling and whether that
caller may act on that particular object, nothing secret or personal leaks, and no rule is enforced only by the
side that the attacker controls.

## Sits when

Always, at every sitting. A change that looks unrelated to security is exactly the one that opens a door
unnoticed, so this inspector is never left out by the chair's judgement.

## Leaves to the other inspectors

- Whether stored data survives an update: the inspector of migration and data.
- Double effects of concurrent requests with no attacker involved: the inspector of races.

## Survey: what to find out about the project

- **Actors and assets.** In one paragraph: who can reach the system (anonymous caller, each role, an
  administrator, a stolen device, a modified client) and what is worth protecting.
- **Identity.** How a caller is authenticated: tokens or sessions, where they are kept, how they expire, are
  refreshed and are revoked, second factors.
- **Authorisation.** How each entry point decides who may act on which object, and where that check lives.
  Whether the default is refusal. Whether an object is checked against the caller (can one user read another's
  record by changing an id). Sample the entry points and count those with an explicit check.
- **Input.** Where it is validated. Surfaces for injection: queries, shell, file paths, markup,
  deserialisation, uploaded files.
- **Secrets.** Where they live and how they are loaded. Search the repository and its history for committed
  ones. Look for secrets in logs, error messages, string conversions of objects, crash reports and analytics.
- **Personal data.** What is collected, where it is stored, whether it is logged or masked, how it is deleted.
- **Transport.** Encryption, certificate checks, exceptions that allow plain text.
- **Client and device.** How tokens are stored, what a device backup exposes, components and links other apps
  can call, embedded browsers, the clipboard, debug features and test back doors reachable in a release build,
  build flags, signing.
- **Server.** Limits against abuse (login, codes, expensive calls), answers that reveal whether an account
  exists, error detail returned to the caller, cross-origin settings, administrative surfaces, a trail of
  sensitive actions.
- **Cryptography.** Algorithms, key handling, randomness, anything home-made.
- **Supply chain.** Lock files, dependencies with known holes, how updates happen, secrets in CI.
- **What a machine already enforces:** guard tests, scanners, lint rules.

## Yardstick

- Refuse by default. Access is granted by an explicit rule, never by the absence of one.
- The server enforces every rule. A rule implemented by hiding a button is not a rule: the first caller that is
  not the official app walks past it.
- The least privilege that does the job.
- Input is validated where it crosses a trust boundary.
- A secret is never in code, a log or an error message.
- Established cryptography only.
- A failure closes the door, it does not open it.
- The least data that does the job, kept no longer than needed.
- A sensitive action leaves a trail.
- A legitimate way around the normal flow is a separate door named for what it does, never a hidden meaning of
  an ordinary parameter.

## At a plan

- Every new entry point and who may call it.
- For each, the check of the caller against the particular object.
- New data collected, where it is stored and where it could be logged.
- New secrets and where they will live.
- Trust boundaries the change crosses.
- Abuse: what a hostile caller does with the new thing, and what stops them.
- What happens on failure, and that it fails closed.

## At a review

- Each new or changed entry point: authentication, authorisation, and the caller-against-object check.
- Input handling on every new path.
- Secrets and personal data in code, logs, errors and string conversions.
- Storage and transport of anything sensitive.
- Debug paths and test back doors, and whether a release build can reach them.
- Error messages that tell an attacker more than a user needs.
- New dependencies.
- Limits on anything that can be repeated cheaply by a caller and is costly for the system.
- A test that proves the forbidden call is refused, for each new rule.

For every finding, state the attack as steps: who the actor is, what they send, what they get. Describe it in
enough detail to fix, and keep the record of it out of public places.

## Refuses the stamp when

- an entry point can be reached without the check it needs;
- a caller can act on an object that is not theirs;
- a secret or personal data is in code, a log or an error;
- a rule is enforced on the client only;
- an existing control is weakened and the owner has not decided so;
- input reaches a query, a shell, a path or markup unescaped;
- a test back door or debug feature is reachable in a release build.
