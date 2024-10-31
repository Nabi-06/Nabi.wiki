# 봉사자 구인
- 프로세스 : 봉사자 구인글 생성 -> 후원자는 봉사자 신청, 후원아동은 후원 요청 -> 작성자가 신청자 확인 페이지에서 수락 및 거절

- 봉사자 구인글 목록을 홈화면에서 중앙에 표시. 인피니트 스크롤로 최적화
- 봉사자 구인글 마감일이 지났을 경우 구인글 마감 처리
- 신청자 확인 페이지
  - 작성한 기본 정보(제목, 모집인원, 모임장소 등)를 사이드바에 표시
  - 수락 / 거절한 유저를 사이드바에 표시
  - 신청자 목록을 후원자와 후원아동으로 나누어 표시

### Code
<details>
  <summary>봉사자 구인글 목록 Hook (infinite scroll)</summary>

  ```javascript
type RecruitListHookProps = (WithProfiles<Tables<"recruits">> & {
  replies: WithProfiles<Tables<"replies">>[];
})[];

function useRecruitList(initialRecruitList: RecruitListHookProps) {
  const observerRef = useRef(null);

  const {
    data: recruitsData,
    fetchNextPage,
    hasNextPage,
    isLoading,
  } = useInfiniteQuery({
    initialData: { pages: [initialRecruitList || []], pageParams: [0] },
    queryKey: ["recruits", { page: "homepage" }],
    queryFn: ({ pageParam }) =>
      clientApi.recruits.getInfiniteRecruits(pageParam),
    getNextPageParam: (lastPage, pages) => {
      if (!lastPage) return;
      if (!pages) return;

      return pages.length;
    },
    initialPageParam: 0,
  });

  useEffect(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting && hasNextPage) {
          fetchNextPage();
        }
      },
      { threshold: 0.5 }
    );

    const currentObserver = observerRef.current;
    if (currentObserver) {
      observer.observe(currentObserver);
    }

    return () => {
      if (currentObserver) {
        observer.unobserve(currentObserver);
      }
    };
  }, [isLoading, hasNextPage, fetchNextPage]);

  return { recruitsData, isLoading, observerRef };
}

export default useRecruitList;
  ```
</details>

<details>
  <summary>봉사자 구인글 작성</summary>

  ```javascript

interface InitialErrMsgs {
  maxSponsorRecruits: string | null;
  maxRecipientRecruits: string | null;
  region: string | null;
  title: string | null;
  deadLineDate: string | null;
  volunteeringDate: string | null;
  content: string | null;
}

const initialErrMsgs = {
  maxSponsorRecruits: null,
  maxRecipientRecruits: null,
  region: null,
  title: null,
  deadLineDate: null,
  volunteeringDate: null,
  content: null,
};

interface NewRecruitForm {
  maxSponsorRecruits: HTMLInputElement;
  maxRecipientRecruits: HTMLInputElement;
  deadLineDate: HTMLInputElement;
  volunteeringDate: HTMLInputElement;
  region: HTMLInputElement;
  title: HTMLInputElement;
  content: HTMLTextAreaElement;
}

type NewRecruitFormEvent = CustomFormEvent<NewRecruitForm>;

function useNewRecruitForm() {
  const router = useRouter();
  const queryClient = useQueryClient();
  const [errMsgs, setErrMsgs] = useState<InitialErrMsgs>(initialErrMsgs);
  const author = useAuthStore((state) => state.currentUser);
  const today = dayjs().format("YYYY-MM-DD");
  const userId = author?.userId;
  const addToast = useToastStore((state) => state.addToast);

  const { mutate: createRecruit } = useMutation<
    { recruitId: string },
    Error,
    TablesInsert<"recruits">
  >({
    mutationFn: (data) => clientApi.recruits.createRecruit(data),
    onSuccess: (newRecruit) => {
      const sponsorMeetData = {
        recruitId: newRecruit.recruitId,
        userId: userId,
        status: "approved",
      };

      insertSponsorMeet(sponsorMeetData);
      const toast: ToastType = {
        id: crypto.randomUUID(),
        title: "봉사자 구인 글 작성 완료",
        content: "봉사자 구인 글 작성을 완료했습니다\n홈페이지로 이동합니다",
        type: "success",
      };
      addToast(toast);
      router.push(`/`);
      queryClient.invalidateQueries({
        queryKey: ["recruits"],
        exact: true,
      });
    },
    onError: () => {
      const toast: ToastType = {
        id: crypto.randomUUID(),
        title: "봉사자 구인 글 작성 실패",
        content: "봉사자 구인 글 작성을 실패했습니다",
        type: "fail",
      };
      addToast(toast);
    },
  });

  const { mutate: insertSponsorMeet } = useMutation<
    unknown,
    Error,
    TablesInsert<"sponsorMeets">
  >({
    mutationFn: (data) => clientApi.sponsorMeets.insertSponsorMeet(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["sponsorMeets"] });

      queryClient.invalidateQueries({
        queryKey: ["recruits"],
      });
    },
    onError: (e) => {
      alert(e.message);
    },
  });

  const throwErrMsgs = (type: string, message: string) => {
    setErrMsgs((prevErrMsgs) => ({ ...prevErrMsgs, [type]: message }));
  };

  const handleSubmitRecruitForm: ComponentProps<"form">["onSubmit"] = async (
    e: NewRecruitFormEvent
  ) => {
    e.preventDefault();
    if (!author?.userId) return;

    const maxSponsorRecruits = +e.target.maxSponsorRecruits.value;
    const maxRecipientRecruits = +e.target.maxRecipientRecruits.value;
    const deadLineDateValue = e.target.deadLineDate.value;
    const volunteeringDateValue = e.target.volunteeringDate.value;
    const region = e.target.region.value;
    const title = e.target.title.value;
    const content = e.target.content.value;
    const isEnd = false;

    const nonFormatDeadLineDate = dayjs(deadLineDateValue);
    const nonFormatVolunteeringDate = dayjs(volunteeringDateValue);

    setErrMsgs(initialErrMsgs);

    if (!title) return throwErrMsgs("title", "제목을 입력해주세요");
    if (isNaN(maxSponsorRecruits) || maxSponsorRecruits <= 0) {
      return throwErrMsgs(
        "maxSponsorRecruits",
        "모집 인원은 1 이상의 숫자로만 작성해주세요"
      );
    }
    if (isNaN(maxRecipientRecruits) || maxRecipientRecruits <= 0) {
      return throwErrMsgs(
        "maxRecipientRecruits",
        "모집 인원은 1 이상의 숫자로만 작성해주세요"
      );
    }

    if (!deadLineDateValue) {
      return throwErrMsgs("deadLineDate", "모집 마감 날짜를 선택해주세요.");
    }
    if (!volunteeringDateValue) {
      return throwErrMsgs("volunteeringDate", "자원 봉사 날짜를 선택해주세요.");
    }

    if (nonFormatVolunteeringDate.isBefore(nonFormatDeadLineDate)) {
      return throwErrMsgs(
        "volunteeringDate",
        "자원 봉사 날짜는 모집 마감 날짜 이후여야 합니다."
      );
    }
    if (!region) return throwErrMsgs("region", "지역을 입력해주세요");
    if (!content) return throwErrMsgs("content", "내용을 작성해주세요");

    const deadLineDate = nonFormatDeadLineDate.format("YYYY-MM-DD HH:mm");
    const volunteeringDate =
      nonFormatVolunteeringDate.format("YYYY-MM-DD HH:mm");

    const recruitData: TablesInsert<"recruits"> = {
      maxSponsorRecruits,
      maxRecipientRecruits,
      deadLineDate,
      volunteeringDate,
      region,
      title,
      content,
      isEnd,
      authorId: userId,
    };

    createRecruit(recruitData);
  };

  return {
    errMsgs,
    today,
    handleSubmitRecruitForm,
  };
}

export default useNewRecruitForm;

  ```

</details>

<details>
  <summary>봉사자 구인글 수정</summary>

  ```javascript

interface InitialErrMsgs {
  maxSponsorRecruits: string | null;
  maxRecipientRecruits: string | null;
  region: string | null;
  title: string | null;
  deadLineDate: string | null;
  volunteeringDate: string | null;
  content: string | null;
}

const initialErrMsgs = {
  maxSponsorRecruits: null,
  maxRecipientRecruits: null,
  region: null,
  title: null,
  deadLineDate: null,
  volunteeringDate: null,
  content: null,
};

interface EditRecruitForm {
  maxSponsorRecruits: HTMLInputElement;
  maxRecipientRecruits: HTMLInputElement;
  deadLineDate: HTMLInputElement;
  volunteeringDate: HTMLInputElement;
  region: HTMLInputElement;
  title: HTMLInputElement;
  content: HTMLTextAreaElement;
}

type EditRecruitFormEvent = CustomFormEvent<EditRecruitForm>;

function useEditRecruitForm(recruitId: string) {
  const queryClient = useQueryClient();
  const router = useRouter();
  const [errMsgs, setErrMsgs] = useState<InitialErrMsgs>(initialErrMsgs);
  const author = useAuthStore((state) => state.currentUser);
  const today = dayjs().format("YYYY-MM-DD");
  const addToast = useToastStore((state) => state.addToast);

  const { data: recruit, isLoading } = useQuery({
    queryKey: ["recruits", { recruitId }],
    queryFn: () => clientApi.recruits.getRecruit(recruitId),
  });

  const { mutate: editRecruit } = useMutation<
    unknown,
    Error,
    Database["public"]["Tables"]["recruits"]["Update"]
  >({
    mutationFn: (data) => clientApi.recruits.editRecruit(recruitId, data),
    onSuccess: () => {
      const id = crypto.randomUUID();
      const title = "봉사활동 구인글 수정 성공";
      const content =
        "봉사활동 구인글 수정을 완료하였습니다\n홈페이지로 이동됩니다";
      const type = "success";
      const toast: ToastType = {
        id,
        title,
        content,
        type,
      };
      addToast(toast);
      queryClient.invalidateQueries({
        queryKey: ["recruits"],
      });
      router.push("/");
    },
    onError: (e) => {
      alert(e.message);
    },
  });

  const throwErrMsgs = (type: string, message: string) => {
    setErrMsgs((prevErrMsgs) => ({ ...prevErrMsgs, [type]: message }));
  };

  const handleSubmitRecruitEditForm: ComponentProps<"form">["onSubmit"] =
    async (e: EditRecruitFormEvent) => {
      e.preventDefault();

      if (!author?.userId) return;

      const maxSponsorRecruits = +e.target.maxSponsorRecruits.value;
      const maxRecipientRecruits = +e.target.maxRecipientRecruits.value;
      const deadLineDateValue = e.target.deadLineDate.value;
      const volunteeringDateValue = e.target.volunteeringDate.value;
      const region = e.target.region.value;
      const title = e.target.title.value;
      const content = e.target.content.value;
      const isEnd = false;

      const nonFormatDeadLineDate = dayjs(deadLineDateValue);
      const nonFormatVolunteeringDate = dayjs(volunteeringDateValue);

      setErrMsgs(initialErrMsgs);

      if (isNaN(maxSponsorRecruits) || maxSponsorRecruits <= 0) {
        return throwErrMsgs(
          "maxSponsorRecruits",
          "모집 인원은 1 이상의 숫자로만 작성해주세요"
        );
      }
      if (isNaN(maxRecipientRecruits) || maxRecipientRecruits <= 0) {
        return throwErrMsgs(
          "maxRecipientRecruits",
          "모집 인원은 1 이상의 숫자로만 작성해주세요"
        );
      }

      if (!deadLineDateValue) {
        return throwErrMsgs("deadLineDate", "모집 마감 날짜를 선택해주세요.");
      }
      if (!volunteeringDateValue) {
        return throwErrMsgs(
          "volunteeringDate",
          "자원 봉사 날짜를 선택해주세요."
        );
      }

      if (nonFormatVolunteeringDate.isBefore(nonFormatDeadLineDate)) {
        return throwErrMsgs(
          "volunteeringDate",
          "자원 봉사 날짜는 모집 마감 날짜 이후여야 합니다."
        );
      }
      if (!region) return throwErrMsgs("region", "지역을 입력해주세요");
      if (!title) return throwErrMsgs("title", "제목을 입력해주세요");
      if (!content) return throwErrMsgs("content", "내용을 작성해주세요");

      const deadLineDate = nonFormatDeadLineDate.format("YYYY-MM-DD HH:mm");
      const volunteeringDate =
        nonFormatVolunteeringDate.format("YYYY-MM-DD HH:mm");

      const recruitEditData: Database["public"]["Tables"]["recruits"]["Insert"] =
        {
          maxSponsorRecruits,
          maxRecipientRecruits,
          deadLineDate,
          volunteeringDate,
          region,
          title,
          content,
          isEnd,
          authorId: author.userId,
        };

      editRecruit(recruitEditData);
    };

  return {
    isLoading,
    recruit,
    errMsgs,
    today,
    handleSubmitRecruitEditForm,
  };
}

export default useEditRecruitForm;

  ```

</details>


### Views
<details>
  <summary>상태별 구인글</summary>

  ![신청하지 않은 구인글](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Recruits/Recruits-notApply.png)
  ![승인 대기 중인 구인글](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Recruits/Recruits-pending.png)
  ![거절된 구인글](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Recruits/Recruits-rejected.png)
  ![승인된 구인글](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Recruits/Recruits-approved.png)
  ![모집 마감된 구인글](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Recruits/Recruits-end.png)
</details>

<details>
  <summary>구인글 생성</summary>

  ![생성 페이지](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Recruits/createRecruit.png)
</details>

<details>
  <summary>구인글 신청자 확인 페이지</summary>

  ![신청자 확인 페이지](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Recruits/recruitApplies.png)
</details>

