# SEIR Foundations: Module 1, Lesson 4 (VPC)

**Student:** Vincent Woods

## Checklist

| Item | File | Done? |
|------|------|-------|
| Bahga section 2.6 | - | Yes |
| `RFC_1918_Explanation.md` | - | Yes |
| Maarek SAA Section 27 | `screenshots/Maarek_Section27_quiz.jpg` | Yes |
| Subnet Mask - Explained video | - | Yes |
| Professor Messer Network+ 1.6 and 1.7 | - | Yes |
| Network architecture | `network_architecture_VincentWoods.txt` | Yes |
| Class EC2 lab in my VPC: port 80, one per public subnet | `screenshots/public_subnet_a.jpg`, `public_subnet_b.jpg`, `public_subnet_c.jpg` | Yes |
| EC2 instance table (Section 5.4) | in this README | Yes |
| Notes: how I put each EC2 in a different subnet | `lesson4_notes.md` | Yes |
| Cisco Binary Game | `screenshots/binary_game_high_score.jpg` | Yes |
| Subnetting practice (20 questions) | `subnetting_practice_VincentWoods.txt` | Yes |

## EC2 instance table

| Instance | Date (local) | Time zone | AZ | Public subnet (from my design) | Private IPv4 | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|----------|--------------|-----------|----|--------------------------------|--------------|--------|-------------|-----------------|------------|-------------|
| A | 2026-12-05 (8:34 PM) | America/New_York | us-east-1a | 10.170.1.0/24 | 10.170.1.69 | vpc-0765aaf5d8682e193 | Forgot to record | ec2-44-201-212-14.compute-1.amazonaws.com | `screenshots/public_subnet_a.jpg` | Yes |
| B | 2026-12-05 (8:34 PM) | America/New_York | us-east-1b | 10.170.2.0/24 | 10.170.2.188 | vpc-0765aaf5d8682e193 | Forgot to record | ec2-54-163-23-90.compute-1.amazonaws.com | `screenshots/public_subnet_b.jpg` | Yes |
| C | 2026-12-05 (8:34 PM) | America/New_York | us-east-1c | 10.170.3.0/24 | 10.170.3.218 | vpc-0765aaf5d8682e193 | Forgot to record | ec2-98-94-110-160.compute-1.amazonaws.com | `screenshots/public_subnet_c.jpg` | Yes |

All three rows use the same VPC ID.

## Summary

- **My binary game high score:** 13,775 (level 4)
- **Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest:** 19/20 on the first try. The one I missed was Q2 (tier and AZ for 10.20.12.50), fixed in the file. The one that took me longest was Q18 (the design-under-constraints question).
- **My VPC CIDR and region:** `10.170.0.0/16` in `us-east-1`
- **The hardest part of the design, in 2-3 sentences:** The hardest part of the design was planning it out on paper with the proper values, making sure every CIDR, subnet and AZ was in order before I built anything in the console.
