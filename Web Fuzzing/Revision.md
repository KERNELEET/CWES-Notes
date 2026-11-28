#### vhost fuzzing
```
gobuster vhost -u http://inlanefreight.htb:81 -w /usr/share/seclists/Discovery/Web-Content/common.txt --append-domain
```

subdomain fuzzing
```
gobuster dns -d inlanefreight.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

## FFUF

`FFUF` offers a highly customizable filtering system, enabling precise control over the displayed output. This allows you to efficiently sift through potentially large amounts of data and focus on the most relevant findings. `FFUF's` filtering options are categorized into multiple types, each serving a specific purpose in refining your results.

| Flag                                           | Description                                                                                                                                                                                                                                                                                       | Example Scenario                                                                                                                             |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `-mc` (match code)                             | Include only responses that match the specified status codes. You can provide a single code, multiple codes separated by commas, or ranges of codes separated by hyphens (e.g., `200,204,301`, `400-499`). The default behavior is to match codes 200-299, 301, 302, 307, 401, 403, 405, and 500. | After fuzzing, you notice many 302 (Found) redirects, but you're primarily interested in 200 (OK) responses. Use `-mc 200` to isolate these. |
| `-fc` (filter code)                            | Exclude responses that match the specified status codes, using the same format as `-mc`. This is useful for removing common error codes like 404 Not Found.                                                                                                                                       | A scan returns many 404 errors. Use `-fc 404` to remove them from the output.                                                                |
| `-fs` (filter size)                            | Exclude responses with a specific size or range of sizes. You can specify single sizes or ranges using hyphens (e.g., `-fs 0` for empty responses, `-fs 100-200` for responses between 100 and 200 bytes).                                                                                        | You suspect the interesting responses will be larger than 1KB. Use `-fs 0-1023` to filter out smaller responses.                             |
| `-ms` (match size)                             | Include only responses that match a specific size or range of sizes, using the same format as `-fs`.                                                                                                                                                                                              | You are looking for a backup file that you know is exactly 3456 bytes in size. Use `-ms 3456` to find it.                                    |
| `-fw` (filter out number of words in response) | Exclude responses containing the specified number of words in the response.                                                                                                                                                                                                                       | You're filtering out a specific number of words from the responses. Use `-fw 219` to filter for responses containing that amount of words.   |
| `-mw` (match word count)                       | Include only responses that have the specified amount of words in the response body.                                                                                                                                                                                                              | You're looking for short, specific error messages. Use `-mw 5-10` to filter for responses with 5 to 10 words.                                |
| `-fl` (filter line)                            | Exclude responses with a specific number of lines or range of lines. For example, `-fl 5` will filter out responses with 5 lines.                                                                                                                                                                 | You notice a pattern of 10-line error messages. Use `-fl 10` to filter them out.                                                             |
| `-ml` (match line count)                       | Include only responses that have the specified amount of lines in the response body.                                                                                                                                                                                                              | You're looking for responses with a specific format, such as 20 lines. Use `-ml 20` to isolate them.                                         |
| `-mt` (match time)                             | Include only responses that meet a specific time-to-first-byte (TTFB) condition. This is useful for identifying responses that are unusually slow or fast, potentially indicating interesting behavior.                                                                                           | The application responds slowly when processing certain inputs. Use `-mt >500` to find responses with a TTFB greater than 500 milliseconds.  |

#### API Fuzzing
```
python3 api_fuzzer.py http://IP:PORT
```

