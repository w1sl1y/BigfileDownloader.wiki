示例：

<pre><code>
`DownloadManager.getInstance()`
                `.setTempFilePath(Environment.getExternalStorageDirectory() + "/temp_download")`
                `.download(url, path, new ICallback() {`
                    `@Override`
                    `public void onProgress(final long len, final long total) {`
                        `long currentTimeMillis = System.currentTimeMillis();`
                        `final float speed = (float) len / (currentTimeMillis - start) / 1000;`
                        `final float downloadPercent = ((float) len / (float) total) * 100;`
                        `runOnUiThread(new Runnable() {`
                            `@Override`
                            `public void run() {`
                                `textView.setText(String.format("已下载： %.2f%%，        速度：%.2f M/S", downloadPercent, speed));`
                            `}`
                        `});`
                    `}`

                    `@Override`
                    `public void onFailed(Throwable e) {`

                    `}`

                    `@Override`
                    `public void onFinish() {`
                        `runOnUiThread(new Runnable() {`
                            `@Override`
                            `public void run() {`
                                `textView.setText("下载完成！！！");`
                            `}`
                        `});`
                    `}`
                `});`
</code></pre>