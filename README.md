# Arkivera-hemsida



för att köra script

docker run --rm \
  -v "/home/davkot01/arkiv/crawl-config-ulricehamn2.yaml:/app/crawl-config.yaml" \
  -v "/home/davkot01/arkiv:/crawls" \
  webrecorder/browsertrix-crawler crawl
