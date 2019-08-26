https://developer.mozilla.org/ja/docs/Web/API/Web_Workers_API

## Things you could probably delegate to Web Worker

### Error reporting
Sentry

### Search Filtering

### For Loop

### non UI related stuff

## require worker file at build time.
otherwise, it makes GET request every time you call `new Worker(path_to_worker_file)`
https://github.com/webpack-contrib/worker-loader
https://github.com/GoogleChromeLabs/worker-plugin