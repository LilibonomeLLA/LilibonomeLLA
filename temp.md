##### Lignes de commande :

```bash
free -h
```

```bash
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
```

```bash
ps -eo comm,rss --sort=-rss | head -15

```
