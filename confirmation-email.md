# Confirmation email — Parents for North Carolina Public Schools

Template for the Resend send that fires on `/signup` success.

## Variables (worker substitutes before sending)

- `{{first}}` — first name from the form
- `{{zoom_url}}` — pasted into worker config when known. If empty string, the "Zoom link is on its way separately" fallback is shown.
- `{{unsubscribe_url}}` — set when unsubscribe handling is wired

## Conditional 6/9 block

The HTML below contains a section wrapped in:

```
<!-- IF_6_9_BEGIN -->
...
<!-- IF_6_9_END -->
```

Worker logic:
- If `signup_6_9 === true`: leave the block in (and substitute `{{zoom_url}}`)
- If `signup_6_9 === false`: strip the block entirely (including the comment markers)

## Subject line

If `signup_6_9 === true`: **You're in — see you June 9**
If `signup_6_9 === false`: **You're in — Parents for North Carolina Public Schools**

## From / Reply-to

- From: `info@parents4ncpublicschools.org` once that's verified in Resend with DKIM/SPF on the domain. Until then, use Resend's default sending domain (e.g. `noreply@<resend-verified-domain>`).
- Reply-to: `info@parents4ncpublicschools.org` (so replies route to wherever Cloudflare Email Routing forwards info@)

---

## Plain text body

```
Thanks{{first ? ", " + first : ""}}. You're on the list with Parents for North Carolina Public Schools.

[IF signup_6_9]
June 9 · No on X onboarding
Tue, June 9 · 7:30—8:30 PM CT · Zoom

{{zoom_url || "We'll send the Zoom link separately once it's finalized."}}

At the meeting, you'll meet other public school parents from across North Carolina, learn what's at stake for public school funding this year, and hear about ways to take action.
[END IF]

When public school parents across North Carolina come together, we can ensure strong public schools for our kids. Glad you're in.

— Parents across North Carolina

---
Parents for North Carolina Public Schools
info@parents4ncpublicschools.org

You're receiving this because you signed up at parents4ncpublicschools.org.
Unsubscribe: {{unsubscribe_url}}
```

---

## HTML body

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<meta name="color-scheme" content="light" />
<meta name="supported-color-schemes" content="light" />
<title>You're in — Parents for North Carolina Public Schools</title>
</head>
<body style="margin:0;padding:0;background:#E9E5CE;font-family:Helvetica,Arial,sans-serif;color:#1A2418">

<div style="display:none;max-height:0;overflow:hidden;mso-hide:all;font-size:1px;line-height:1px;color:#E9E5CE">
You're on the list with Parents for North Carolina Public Schools.
</div>

<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" bgcolor="#E9E5CE" style="background:#E9E5CE">
  <tr>
    <td align="center" style="padding:32px 16px">

      <table role="presentation" width="560" cellpadding="0" cellspacing="0" border="0" style="max-width:560px;width:100%">

        <tr><td style="padding:0 0 28px">
          <table role="presentation" cellpadding="0" cellspacing="0" border="0">
            <tr>
              <td width="44" style="padding-right:14px;vertical-align:middle">
                <table role="presentation" cellpadding="0" cellspacing="0" border="0">
                  <tr><td width="44" height="44" bgcolor="#B25048" style="background:#B25048;border-radius:22px" align="center">
                    <table role="presentation" cellpadding="0" cellspacing="0" border="0">
                      <tr><td width="32" height="32" bgcolor="#C99633" style="background:#C99633;border-radius:16px" align="center">
                        <table role="presentation" cellpadding="0" cellspacing="0" border="0">
                          <tr><td width="16" height="16" bgcolor="#E9E5CE" style="background:#E9E5CE;border-radius:8px"></td></tr>
                        </table>
                      </td></tr>
                    </table>
                  </td></tr>
                </table>
              </td>
              <td style="vertical-align:middle;font-family:Helvetica,Arial,sans-serif;font-weight:700;font-size:16px;line-height:1.15;text-transform:uppercase;letter-spacing:.01em;color:#1A2418">
                Parents for North Carolina<br/>Public Schools
              </td>
            </tr>
          </table>
        </td></tr>

        <tr><td style="padding:0 0 20px">
          <h1 style="margin:0;font-family:Helvetica,Arial,sans-serif;font-weight:800;font-size:44px;line-height:.95;letter-spacing:.005em;text-transform:uppercase;color:#1A2418">
            You're in.
          </h1>
        </td></tr>

        <tr><td style="padding:0 0 18px;font-family:Helvetica,Arial,sans-serif;font-size:16px;line-height:1.6;color:#1A2418">
          Thanks{{#first}}, {{first}}{{/first}}. You're on the list with Parents for North Carolina Public Schools.
        </td></tr>

<!-- IF_6_9_BEGIN -->
        <tr><td style="padding:6px 0 22px">
          <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" bgcolor="#D9D5C0" style="background:#D9D5C0;border:2px solid #1A2418;border-radius:14px">
            <tr><td style="padding:20px 22px">
              <div style="font-family:Helvetica,Arial,sans-serif;font-weight:700;font-size:11px;text-transform:uppercase;letter-spacing:.14em;color:#2F5E3D;margin:0 0 8px">
                June 9 · No on X onboarding
              </div>
              <div style="font-family:Helvetica,Arial,sans-serif;font-weight:800;font-size:22px;line-height:1.15;text-transform:uppercase;letter-spacing:.01em;color:#1A2418;margin:0 0 6px">
                Tue, June 9<br/>7:30—8:30 PM CT
              </div>
              <div style="font-family:Helvetica,Arial,sans-serif;font-weight:600;font-size:12px;text-transform:uppercase;letter-spacing:.12em;color:#1A2418;opacity:.65">
                On Zoom
              </div>

              {{#zoom_url}}
              <div style="margin:18px 0 0">
                <a href="{{zoom_url}}" style="display:inline-block;background:#1A2418;color:#E9E5CE;text-decoration:none;font-family:Helvetica,Arial,sans-serif;font-weight:700;font-size:14px;text-transform:uppercase;letter-spacing:.06em;padding:13px 20px;border-radius:8px">Open the Zoom link →</a>
              </div>
              <div style="margin:10px 0 0;font-family:Helvetica,Arial,sans-serif;font-size:12px;line-height:1.5;color:#1A2418;opacity:.65;word-break:break-all">
                {{zoom_url}}
              </div>
              {{/zoom_url}}

              {{^zoom_url}}
              <div style="margin:14px 0 0;font-family:Helvetica,Arial,sans-serif;font-size:14px;line-height:1.55;color:#1A2418">
                We'll send the Zoom link separately once it's finalized. Keep an eye out closer to the meeting.
              </div>
              {{/zoom_url}}
            </td></tr>
          </table>
        </td></tr>

        <tr><td style="padding:0 0 22px;font-family:Helvetica,Arial,sans-serif;font-size:15px;line-height:1.6;color:#1A2418">
          At the meeting, you'll meet other public school parents from across North Carolina, learn what's at stake for public school funding this year, and hear about ways to take action.
        </td></tr>
<!-- IF_6_9_END -->

        <tr><td style="padding:0 0 28px;font-family:Helvetica,Arial,sans-serif;font-size:15px;line-height:1.6;color:#1A2418">
          When public school parents across North Carolina come together, we can ensure strong public schools for our kids. Glad you're in.
        </td></tr>

        <tr><td style="padding:0 0 36px">
          <span style="display:inline-block;font-family:Helvetica,Arial,sans-serif;font-weight:700;font-size:12px;text-transform:uppercase;letter-spacing:.16em;color:#B25048">
            — Parents across North Carolina
          </span>
        </td></tr>

        <tr><td style="padding-top:18px;border-top:1px dashed rgba(26,36,24,.25);font-family:Helvetica,Arial,sans-serif;font-size:13px;line-height:1.55;color:#1A2418">
          Parents for North Carolina Public Schools<br/>
          <a href="mailto:info@parents4ncpublicschools.org" style="color:#1A2418;text-decoration:underline">info@parents4ncpublicschools.org</a>
        </td></tr>

        <tr><td style="padding:14px 0 0;font-family:Helvetica,Arial,sans-serif;font-size:10px;line-height:1.55;letter-spacing:.12em;text-transform:uppercase;color:#1A2418;opacity:.55">
          You're receiving this because you signed up at <a href="https://parents4ncpublicschools.org" style="color:#1A2418">parents4ncpublicschools.org</a>. <a href="{{unsubscribe_url}}" style="color:#1A2418;text-decoration:underline">Unsubscribe</a>.
        </td></tr>

      </table>

    </td>
  </tr>
</table>

</body>
</html>
```

---

## Implementation notes for the worker

1. **Substitute `{{first}}`** — use the value from the form. If empty, render the greeting as just "Thanks." (the mustache section `{{#first}}, {{first}}{{/first}}` should evaluate to empty string when `first` is empty).

2. **Substitute `{{zoom_url}}`** — pulled from worker config / env var. If empty, render the "we'll send separately" fallback.

3. **Conditional 6/9 block** — strip everything between `<!-- IF_6_9_BEGIN -->` and `<!-- IF_6_9_END -->` (inclusive of the markers) when `signup_6_9 === false`. Do the same in the plaintext (the `[IF signup_6_9] ... [END IF]` block).

4. **Subject line** — pick by `signup_6_9` value (see above).

5. **Send both HTML and plaintext** parts so clients that strip HTML still have something readable.

6. **Track or log** the send in Airtable contact_log (e.g. `event: confirmation_email_sent`, `last_attempt_method: email`) so we know who got what.
