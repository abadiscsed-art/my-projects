"""ينشر ملفات بايثون من مجلد codes إلى موقعك على GitHub Pages."""
import base64
import html
import json
import sys
import urllib.error
import urllib.request
from getpass import getpass
from pathlib import Path

API = "https://api.github.com"
CODES = Path(__file__).parent / "codes"


def call(token, method, path, data=None, allow=()):
    """يرسل طلباً إلى GitHub ويعيد (رمز الحالة، الرد)."""
    request = urllib.request.Request(
        API + path,
        method=method,
        data=json.dumps(data).encode() if data else None,
        headers={
            "Authorization": f"Bearer {token}",
            "Accept": "application/vnd.github+json",
        },
    )
    try:
        with urllib.request.urlopen(request) as response:
            return response.status, json.loads(response.read() or "{}")
    except urllib.error.HTTPError as error:
        if error.code in allow:
            return error.code, {}
        sys.exit(f"خطأ {error.code}: {error.read().decode()}")


def build_page(user, files):
    sections = "".join(
        f"<h2>{html.escape(f.name)}</h2>"
        f"<pre dir='ltr'><code>{html.escape(f.read_text(encoding='utf-8'))}</code></pre>"
        for f in files
    )
    return f"""<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>أكوادي</title>
<style>
body {{ font-family: sans-serif; max-width: 800px; margin: auto; padding: 16px; }}
pre {{ background: #1e1e1e; color: #eee; padding: 12px; overflow-x: auto; text-align: left; }}
</style>
</head>
<body>
<h1>أكوادي</h1>
{sections}
<a href="https://github.com/{user}">حسابي على GitHub</a>
</body>
</html>"""


def main():
    CODES.mkdir(exist_ok=True)
    files = sorted(CODES.glob("*.py"))
    if not files:
        sys.exit(f"ضع ملفات .py داخل المجلد {CODES} ثم شغّل السكربت من جديد.")

    print("ستصبح هذه الملفات علنية، وستُستبدل الصفحة الرئيسية الحالية إن وجدت:")
    for f in files:
        print(" -", f.name)
    if input("تأكد أنها لا تحتوي كلمات سر. متابعة؟ (y/n): ").lower() != "y":
        return

    token = getpass("الصق GitHub token (لن يظهر أثناء اللصق): ").strip()
    user = call(token, "GET", "/user")[1]["login"]
    name = f"{user}.github.io"
    repo_path = f"/repos/{user}/{name}"

    status, repo = call(token, "GET", repo_path, allow=(404,))
    if status == 404:
        repo = call(token, "POST", "/user/repos", {"name": name, "auto_init": True})[1]

    status, old = call(token, "GET", f"{repo_path}/contents/index.html", allow=(404,))
    body = {
        "message": "Update site",
        "content": base64.b64encode(build_page(user, files).encode()).decode(),
    }
    if status == 200:
        body["sha"] = old["sha"]
    call(token, "PUT", f"{repo_path}/contents/index.html", body)

    # 409 تعني أن Pages مفعّل من قبل
    source = {"source": {"branch": repo["default_branch"], "path": "/"}}
    call(token, "POST", f"{repo_path}/pages", source, allow=(409,))

    print(f"تم! انتظر بضع دقائق ثم افتح: https://{name}")


if __name__ == "__main__":
    main()
