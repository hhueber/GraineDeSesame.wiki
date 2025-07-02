## Cluster UNIL

```bash
module load cuda hashcat
hashcat --force -O -w 4 --opencl-device-types 1,2 -m 0 -a 0 les_hashes_a_cracker.txt le_dico.txt -r les_regles.rule
```

```bash
srun -c 8 --mem 32G --partition gpu-l40 --reservation=password_day --gres gpu:8 --pty bash -c "module load cuda hashcat;hashcat --force -O -w 4 --opencl-device-types 1,2 -m 0 -a 0 /users/username/hashcat_test/hashcat-6.2.6/current_hash /reference/weakpass/weakpass_4.txt -r /users/username/hashcat_test/hashcat-6.2.6/rules/OneRuleToRuleThemAll.rule"
```
