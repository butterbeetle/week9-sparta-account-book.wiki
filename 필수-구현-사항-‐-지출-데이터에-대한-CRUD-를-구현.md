# 📌 지출 CRUD
- [Custom Hook](https://github.com/butterbeetle/week9-sparta-account-book/wiki/Custom-Hook#%EF%B8%8F-usetoast) 을 사용한 토스트 기능
- [Custom Hook](https://github.com/butterbeetle/week9-sparta-account-book/wiki/Custom-Hook#%EF%B8%8F-useme-userecord) 을 사용한 유저 상태관리
- [Custom Hook](https://github.com/butterbeetle/week9-sparta-account-book/wiki/Custom-Hook#%EF%B8%8F-useme-userecord) 을 사용한 지출 데이터 상태관리

## ✔️ 지출 데이터 생성
- 리랜더링을 막고자 useRef 사용

### 💻 Code
<details>
<summary>CreateRecordData.jsx</summary>

```javascript
export default function CreateRecordData() {
  // 커스텀 훅
  const { createRecord } = useRecord();
  const toast = useToast();
  const { user} = useMe();

  // Id 설정
  const dateId = useId();
  const categoryId = useId();
  const amountId = useId();
  const contentId = useId();

  const inputRef = useRef([]);

  const createRecordDataHandler = async () => {

    const category = inputRef.current[1].value;
    const amount = inputRef.current[2].value;
    const content = inputRef.current[3].value;

    // 여러가지 유효성 검사
    if (!category || !amount || !content) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "항목, 금액, 내용은 필수 사항 입니다!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    if (category.length > 6) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "항목은 6자내로 입력해주세요!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    if (isNaN(amount) || +amount < 0) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "올바른 금액을 입력해주세요!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    if (+amount > 1e10) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "이렇게 많은 돈을 사용했을리가 없잖아..!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    if (content.length > 30) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "내용은 30자내로 입력해주세요!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    const newRecordData = {
      id: uuidv4(),
      userId: user.id,
      createdBy: user.nickname,
      date: inputRef.current[0].value,
      category,
      amount,
      content,
    };

    try {
      const response = await createRecord(newRecordData);
      toast.createToast({
        id: uuidv4(),
        title: "SUCCESS",
        content: "지출 등록에 성공했습니다!!",
        time: 3000,
        variant: "success",
      });
    } catch (error) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "미지의 존재가 등록을 방해했습니다..",
        time: 3000,
        variant: "error",
      });
    }

    // 데이터 입력 후 Input 초기화
    inputRef.current[0].value = formatDate(new Date(), "full");
    inputRef.current[1].value = "";
    inputRef.current[2].value = "";
    inputRef.current[3].value = "";
  };
}
```

</details>

### 📷 View
<details>
<summary>동작 확인</summary>

<img width="800" alt="홈화면" src="https://github.com/butterbeetle/week9-sparta-account-book/assets/50831567/14cf0a4f-b134-44a1-b570-328828f8966e"> 

</details>

## ✔️ 지출 데이터 수정, 삭제
- loader로 미리 데이터 불러오기

### 💻 Code
<details>
  <summary>RecordDetailPage.jsx</summary>
  <br/>

```javascript
export default function RecordDetailPage() {
  const [openModal, setOpenModal] = useState(false);
  const nav = useNavigate();

  // 커스텀 훅
  const { deleteRecord, updateRecord } = useRecord();
  const toast = useToast();
  const { user } = useMe();

  // loader로 미리 받아온 데이터
  const {
    id: recordId,
    date,
    category,
    content,
    amount,
    userId: recordUserId,
  } = useLoaderData();

  // Id 설정
  const dateId = useId();
  const categoryId = useId();
  const amountId = useId();
  const contentId = useId();

  const inputRef = useRef([]);

  const updateRecordDataHandler = async () => {
    const category = inputRef.current[1].value;
    const amount = inputRef.current[2].value;
    const content = inputRef.current[3].value;

    // 여러 유효성 검사
    if (!category || !amount || !content) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "항목, 금액, 내용은 필수 사항 입니다!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    if (category.length > 6) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "항목은 6자내로 입력해주세요!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    if (isNaN(amount) || +amount < 0) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "올바른 금액을 입력해주세요!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    if (+amount > 1e10) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "이렇게 많은 돈을 사용했을리가 없잖아요..",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    if (content.length > 30) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "내용은 30자내로 입력해주세요!!",
        time: 3000,
        variant: "error",
      });
      return null;
    }

    const newRecordData = {
      id: recordId,
      userId: user.userId,
      createdBy: user.nickname,
      date: inputRef.current[0].value,
      category: inputRef.current[1].value,
      amount: inputRef.current[2].value,
      content: inputRef.current[3].value,
    };

    try {
      const response = await updateRecord(newRecordData);
      toast.createToast({
        id: uuidv4(),
        title: "SUCCESS",
        content: "지출 수정에 성공했습니다!!",
        time: 3000,
        variant: "success",
      });
      nav("/", { replace: true });
    } catch (error) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "미지의 존재가 수정을 방해했습니다..",
        time: 3000,
        variant: "error",
      });
    }
  };

  const deleteRecordDataHandler = () => {
    try {
      deleteRecord(recordId);
      toast.createToast({
        id: uuidv4(),
        title: "SUCCESS",
        content: "지출 데이터를 삭제했습니다!!",
        time: 3000,
        variant: "success",
      });
      nav("/", { replace: true });
    } catch (error) {
      toast.createToast({
        id: uuidv4(),
        title: "FAILED",
        content: "미지의 존재가 삭제를 방해했습니다..",
        time: 3000,
        variant: "error",
      });
    }
  };
}
```

</details>

### 📷 View
<details>
  <summary>동작 확인</summary>
  <br/>

<img width="800" alt="홈화면" src="https://github.com/butterbeetle/week9-sparta-account-book/assets/50831567/4c22aaaa-97c3-4627-b87b-bcf82d6daf6a"> 


</details>