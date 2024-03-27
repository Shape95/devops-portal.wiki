Gitlab Repository에 들어가면 있는 왼쪽 설정 탭의 순서는 **소프트웨어 개발 흐름과 같다**

![Pasted image 20240327113755](https://github.com/Shape95/devops-portal/assets/62497897/647eec2c-6796-4771-b3be-04a63dfc8922)


1. **Manage** 
	- 개발자 관리 및 권한 할당(관리자, 개발자 등)
2. **Plan** 
	- Issue : 프로젝트 이슈(버그, 에러, 업데이트 등) 관리
	- Milestones : 큰 업데이트나 관리 포인트, 진행 사항 구분, 데드라인 설정
		- ex) 대규모 게임 업데이트 or 기능 추가, 관리 포인트 및 큰 전환점
3. **Code**
	- 코드 형상관리
	- 브랜치 관리, 보안 설정
4. **Build**
	- 프로그램 빌드, 컴파일, 패키징
	- 자동 빌드 관리 있음
5. **Secure**
	- 코드에서 나올 수 있는 보안 측면의 검사 기능
6. **Deploy**
	- 코드를 통한 자동 배포
	- 배포는 Releases 를 통해 설정이 가능한데, 브랜치 전략에서 master branch를 기준으로 특정 분기점(Tag:1.0 버전, 2.0 버전 등) 기준으로 배포한다.
	- 각 Release에 Tag 번호와 Milestone 기점을 명시하고 배포 준비 완료

7. **Operate**
	- 서버 관리는 직접 서버에 들어가지 않고 자동 관리 flow를 만들어 두는 게 효율적임
	- 관리 포인트
		- docker를 사용한다면 cluster 자동 구성
		- Environments 구성 : Terraform, Ansible 등의 툴을 이용한다.
			- +) Ansible은 다중 서버 구성, Device의 구성에 유리
		![Pasted image 20240327161602](https://github.com/Shape95/devops-portal/assets/62497897/4b9e24e4-728e-4d9a-a243-aeed0a11eea2)

8. **Monitor**
	- 서버 CPU 사용량 관리, 메모리 용량 관리 등 툴들로 자동 구성 후 Slack에 자동 알림기능까지 구성 가능
	![Pasted image 20240327161756](https://github.com/Shape95/devops-portal/assets/62497897/434e6d1e-d48a-4b71-bdba-c155e81e0ea2)

9. **Analyze**
	- 배포 관리 후 분석
	- 데이터 분석 및 시각화
	- 필요한 기능 산출 후 다시 개발 단계로 돌아감