You'll find an Apache-style access log at /app/access.log. Parse it and write a summary to /app/report.json. The output must be a JSON object with exactly these three keys:

- total_requests: integer, the total number of request lines in the log
- unique_ips: integer, the number of distinct client IP addresses that appear in the log
- top_path: string, the URL path that was requested the most times

Client IP is the first whitespace-separated field on each line. URL path is the second token inside the quoted request (for example, /index.html in "GET /index.html HTTP/1.1"). Blank lines are not requests.

Success criteria:
1. A file exists at /app/report.json and contains valid JSON.
2. The "total_requests" value equals the number of request lines in /app/access.log.
3. The "unique_ips" value equals the count of distinct client IP addresses in /app/access.log.
4. The "top_path" value is the URL path with the highest request count in /app/access.log.
