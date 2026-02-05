## (a) Unnormalized schema and dependency analysis

### 1.

STUDENT (__STU_NUM__, STU_LNAME, STU_MAJOR, DEPT_CODE, DEPT_NAME, DEPT_PHONE, COLLEGE_NAME, ADVISOR_LNAME, ADVISOR_OFFICE, ADVISOR_BLDG, ADVISOR_PHONE, STU_GPA, STU_HOURS, STU_CLASS)

### 2.

Assumptions:

- STU_NUM is the Primary Key. If I know the student number, I know everything else about that specific student
- DEPT_CODE determines the DEPT_NAME, DEPT_PHONE, and COLLEGE_NAME
- ADVISOR_LNAME determines the ADVISOR_OFFICE, ADVISOR_BLDG, and ADVISOR_PHONE
- STU_HOURS determines STU_CLASS

![Dependency Diagram](dependency_diagram.png)

## (b) Normalization to 3NF (or justified 2NF)

- STUDENT (__STU_NUM__, STU_LNAME, STU_GPA, STU_HOURS, DEPT_CODE, ADVISOR_LNAME)
  - Foreign Keys: DEPT_CODE (references DEPARTMENT), ADVISOR_LNAME (references ADVISOR)
- DEPARTMENT (__DEPT_CODE__, DEPT_NAME, DEPT_PHONE, COLLEGE_NAME)
- ADVISOR (__ADVISOR_ID__, ADVISOR_LNAME, ADVISOR_OFFICE, ADVISOR_BLDG, ADVISOR_PHONE)
- CLASS_CHART (__STU_HOURS__, STU_CLASS)


I added "ADVISOR_ID" attribute to avoid using ADVISOR_LNAME as PK for ADVISOR tables, since persons last name isn't a reliable PK.

![Normalized Dependency Diagram](normalized_dependency_diagram.png)

## (c) Crow’s Foot ERD

![ERD](erd.png)