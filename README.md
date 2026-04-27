# Arkivera-hemsida



för att köra script

docker run --rm \
  -v /home/davkot01/arkiv/crawl-config-ulricehamn-se.yaml:/app/crawl-config.yaml:ro \
  -v /home/davkot01/arkiv:/crawls \
  webrecorder/browsertrix-crawler \
  crawl --config /app/crawl-config.yaml
