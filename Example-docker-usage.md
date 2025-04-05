# Example docker compose file

```yml
services:
  torcolo:
    image: m1gnus/torcolo:1.0.0
    restart: unless-stopped
    networks:
      - torcolo
    volumes:
      - ./config.ini:/app/config.ini
      - torcolodb:/app/torcolodb

  frontorcolo:
    image: m1gnus/frontorcolo:1.0.0
    restart: unless-stopped
    networks:
      - torcolo
    environment:
      - PUBLIC_TORCOLO_URL=http://torcolo
      - TORCOLO_TOKEN=changeme

volumes:
  torcolodb:

networks:
  torcolo:
```