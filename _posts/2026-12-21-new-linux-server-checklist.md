---
title: "새 리눅스 서버 초기 설정 체크리스트"
date: 2026-12-21 00:00:00 +0900
description: "새 Debian 서버에서 SSH 접속을 유지하며 계정과 방화벽을 정리하고, 보안 업데이트와 HTTPS 갱신을 확인하는 순서."
categories: [Linux, Security]
tags: [debian, ssh, ufw, nginx, lets-encrypt]
---

새 VPS에서 SSH 설정과 방화벽을 연달아 바꾸다 접속이 끊기면, 어느 쪽에서 막혔는지부터 알아내야 한다. 설정을 한 단계씩 바꾸고 매번 새 연결로 확인하면 원인을 좁히기 쉽다. David Álvarez Rosa의 개인 서버 체크리스트를 바탕으로, Debian 서버 한 대를 준비할 때 무엇을 어떤 순서로 확인할지 정리했다. [GeekNews 소개와 토론](https://news.hada.io/topic?go=comments&id=38916) · [David Álvarez Rosa의 원문](https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/)

## 1. 관리자 계정으로 새 SSH 연결부터 열기

첫 로그인에는 호스팅 업체가 제공한 관리 계정이나 콘솔을 사용한다. 일반 관리자 계정이 없다면 만들고 `sudo` 권한을 준다. 개별 관리자 계정으로 작업하면 평소에는 일반 권한을 쓰고 시스템 설정을 바꿀 때만 권한을 높일 수 있다. 서버 패키지도 초기에 갱신해 둔다.

로컬에서 관리자 계정에 공개 키를 등록한 뒤, 기존 SSH 창을 열어 둔 채 별도 터미널에서 접속한다. 아래 예시의 계정명과 호스트는 실제 값으로 바꾼다. 새 세션에서 `sudo -v`까지 성공해야 계정과 권한을 모두 확인한 셈이다. [Debian OpenSSH 클라이언트 매뉴얼](https://manpages.debian.org/trixie/openssh-client/ssh_config.5.en.html)

```bash
ssh -o ControlPath=none -o PreferredAuthentications=publickey admin@server.example.com
```

관리자 계정으로 운영할 수 있고 별도 인증 수단이 필요 없는 환경이라면, SSH 설정에 `PermitRootLogin no`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`를 적용할 수 있다. 설정 파일의 읽기 순서에 따라 먼저 정해진 값이 우선하므로, `sudo sshd -T`로 유효 설정을 확인한다. `Match` 규칙을 쓰는 서버에서는 `-C`로 대상 사용자의 접속 조건도 지정해 확인한다. 그런 다음 `sudo sshd -t && sudo systemctl reload ssh`로 검사를 통과한 설정을 반영하고, 별도 터미널에서 다시 접속해 본다. [OpenSSH 설정 매뉴얼](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html) · [sshd 검사 옵션](https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html)

## 2. 방화벽을 켜기 전에 관리 경로 확인하기

호스팅 업체의 복구 콘솔에 들어갈 수 있는지 먼저 확인한다. 호스트 방화벽으로 UFW를 쓰는 새 서버라면 수신 트래픽을 기본 차단하고, 활성화하기 **전에** 현재 SSH 포트를 허용한다. 아래는 TCP 22번을 쓰는 경우다. 관리망이나 고정 IP에서만 접속할 수 있다면 허용 범위도 그에 맞게 좁힌다. [UFW 원격 관리 매뉴얼](https://manpages.debian.org/trixie/ufw/ufw.8.en.html#REMOTE_MANAGEMENT)

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status verbose
```

UFW를 처음 활성화할 때 기존 SSH 연결이 끊길 수 있다. 적용 후 새 SSH 연결이 열리는지 확인하고, 클라우드 방화벽을 함께 쓰는 경우에는 두 곳의 허용 규칙을 모두 살펴본다. 공개 웹 서비스를 올릴 때는 필요한 포트를 그때 추가한다.

## 3. 업데이트와 로그가 계속 관리되게 하기

Debian에서 `unattended-upgrades`를 사용하면 설정된 저장소의 업데이트를 자동으로 적용할 수 있다. 보안 저장소가 허용 대상에 들어 있는지 확인하고, `sudo unattended-upgrade --dry-run`과 `systemctl list-timers --all apt-daily-upgrade.timer`로 설정과 일정을 점검한다. 실제 적용 결과는 `/var/log/unattended-upgrades/`에서 확인할 수 있다. 재부팅이 필요한 업데이트는 서비스 일정과 함께 관리한다. [Debian 자동 업데이트 안내](https://wiki.debian.org/PeriodicUpdates) · [unattended-upgrade 매뉴얼](https://manpages.debian.org/trixie/unattended-upgrades/unattended-upgrades.8.en.html)

원문에서 소개한 Fail2ban은 반복되는 인증 실패를 감지해 해당 IP를 임시 차단한다. 사용한다면 서비스 실행 상태와 함께 `sudo fail2ban-client status sshd`로 SSH 감시 규칙이 로드됐는지 확인하고, 실제 인증 로그가 기록되는 곳과 감시 설정이 맞는지 살펴본다. [Fail2ban 설정 매뉴얼](https://manpages.debian.org/trixie/fail2ban/jail.conf.5.en.html)

초기 설정 때 호스트 이름과 UTF-8 로케일도 점검한다. 여러 서버의 로그를 함께 볼 때는 시스템 시간대를 UTC로 통일하면 사건 순서를 맞추기 쉽다. 사용자가 보는 현지 시각은 애플리케이션에서 표시할 수 있다. 셸과 프롬프트는 관리할 사람이 쓰기 편한 것으로 고르면 된다. [GeekNews 토론](https://news.hada.io/topic?go=comments&id=38916)

## 4. 공개 웹 서버는 HTTPS 갱신까지 점검하기

nginx를 공개할 서버라면 DNS의 `A` 레코드가 의도한 IPv4 주소를 가리키는지 확인한다. IPv6도 제공한다면 `AAAA`와 외부 접속을 함께 확인한다. `AAAA`가 남아 있으면 Let’s Encrypt는 도메인 검증의 첫 연결에서 IPv6를 우선한다. IPv4에서 페이지가 열려도 IPv6가 다른 서버를 가리키면 인증서 발급에 실패할 수 있다. [Let’s Encrypt의 IPv6 검증 방식](https://letsencrypt.org/docs/ipv6-support/)

HTTP-01 방식에서는 외부에서 TCP 80번으로 들어올 수 있어야 한다. DNS를 연결하고 nginx에 해당 도메인의 `server_name`을 지정한 뒤, 외부 네트워크에서 의도한 페이지가 열리는지 확인한다. 443번도 허용하고 Debian의 `certbot`과 `python3-certbot-nginx`를 설치했다면 다음과 같이 인증서를 발급하고 갱신을 시험할 수 있다. [Let’s Encrypt의 검증 방식](https://letsencrypt.org/docs/challenge-types/) · [Debian Certbot nginx 플러그인](https://packages.debian.org/trixie/python3-certbot-nginx)

```bash
sudo certbot --nginx -d server.example.com
sudo certbot renew --dry-run
```

브라우저에서 HTTPS 페이지가 열리는지 확인하고, 갱신 시험과 별도로 예약 작업이 등록돼 있는지도 점검한다. HTTP-01로 계속 갱신한다면 이후에도 80번을 통한 검증 경로가 필요하다. [Certbot 자동 갱신 문서](https://eff-certbot.readthedocs.io/en/stable/using.html#automated-renewals) · [Let’s Encrypt의 80번 포트 안내](https://letsencrypt.org/docs/allow-port-80/)

## 서버를 다시 만들 때 남겨 둘 것

SSH 접속 경로, 열어 둔 포트와 이유, 업데이트 정책, 인증서 갱신 방식, 복구 콘솔 위치를 기록해 두면 다음 서버에서 같은 항목을 다시 확인할 수 있다. 서버가 늘어나면 공통 설정을 Ansible 플레이북처럼 버전 관리할 수 있는 형태로 옮긴다. 서버별 도메인과 허용 대역은 변수로 두고, 새 서버에서 SSH 접속부터 HTTPS 갱신 시험까지 같은 순서로 검증한다. [Ansible 플레이북 문서](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html)
