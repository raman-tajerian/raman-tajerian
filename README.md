gh repo clone raman-tajerian/raman-tajerian ~/raman-tajerian 2>/dev/null || true && cd ~/raman-tajerian && git pull && cat <<'EOF' > README.md
### raman-tajerian@github ~ $ whoami

Raman Tajerian — Developer · Cloud & Backend · Systems

### raman-tajerian@github ~ $ ./links.sh

[![LinkedIn](https://img.shields.io/badge/LinkedIn-raman--tajerian-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/raman-tajerian)
[![GitHub](https://img.shields.io/badge/GitHub-raman--tajerian-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/raman-tajerian)
EOF
git add README.md && git commit -m "Uppdatera profil-README enligt mall" && git push
