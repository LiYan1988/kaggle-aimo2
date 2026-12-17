# AIMO Progress Prize 2

- Competition: https://www.kaggle.com/competitions/ai-mathematical-olympiad-progress-prize-2
- Reading: `../AIMO_2_top_solutions.md`, `/home/b81imd/learning/Notes/work/kaggle/aimo-sota-roadmap.md`

## Data

Rules must be accepted on the competition page before the API allows downloads (otherwise HTTP 403). Then, from this folder:

```bash
export KAGGLE_API_TOKEN="$(cat ~/.kaggle/access_token)"
export SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
kaggle competitions download -c ai-mathematical-olympiad-progress-prize-2 -p dataset && unzip -o dataset/*.zip -d dataset
```

`dataset/` is git-ignored.
