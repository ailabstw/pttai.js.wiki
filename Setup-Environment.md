## Require

* python2, pip
* node, npm
* golang (>= 1.10)

## Steps

```bash
# setup backend
go get github.com/ailabstw/go-pttai; cd ${GOPATH}/src/github.com/ailabstw/go-pttai; ./scripts/init_cookiecutter.sh; source __/bin/activate
./scripts/gptt-testnet.sh

# setup frontend
cd .. ; git clone git@gitlab.corp.ailabs.tw:ptt.ai/pttai.js.git ; cd ./pttai.js
./scripts/setup.sh
npm start
```

## Troubleshooting

### `strings.Builder undefined`

If you are facing this issue, please update your golang to version 1.10 or above.