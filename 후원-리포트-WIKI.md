## 후원 리포트
- 사전에 생성한 더미데이터를 기반으로 Chart.js를 활용해 차트를 화면에 표시
- 스크롤에 따라 썸네일 애니메이션 출력

### Code
<details>
  <summary>차트 구현 일부 코드</summary>

  ```javascript

Chart.register(ArcElement, Tooltip, Title);

type IncomeDataType = {
  [key: string]: string | number;
};

type IncomeType = {
  donations: number;
  otherIncome: number;
  incomeFromDonations: number;
};

const convertNumber = (object: IncomeDataType) => {
  for (const key in object) {
    object[key] = Number(object[key]);
  }
  return object as IncomeType;
};
const income = convertNumber(incomeData);

const sumValue = (object: IncomeType) => {
  let value = 0;
  for (const key in object) {
    value += object[key as keyof IncomeType];
  }
  return value;
};
const allIncome = sumValue(income);

const data = {
  labels: ["기부금", "기부금 외 수입", "기부금 운용을 통한 수입"],
  datasets: [
    {
      data: Object.values(income),
      backgroundColor: ["orange", "skyblue", "gray"],
      borderColor: ["orange", "skyblue", "gray"],
    },
  ],
};

const options = {
  plugins: {
    title: {
      position: "bottom" as const,
      display: true,
      text: `${allIncome.toLocaleString()}원`,
      font: {
        size: 30,
      },
    },
  },
  cutout: "80%",
};

function IncomeChart() {
  return (
    <div className="pt-24">
      <section className="w-64 h-64 relative m-auto">
        <Doughnut className="w-64 h-64 m-auto" data={data} options={options} />
        <h2 className="font-bold text-2xl absolute top-[35%] left-[50%] translate-x-[-50%]">
          2023 수입
        </h2>
      </section>

      <ul className="w-96 m-auto border-t-2 border-black pt-4">
        {Object.values(income).map((label, index) => (
          <li key={label} className="flex items-center justify-between">
            <div className="flex items-center gap-x-3">
              <div
                style={{ background: data.datasets[0].backgroundColor[index] }}
                className={`w-5 h-5`}
              />
              <p>{data.labels[index]}</p>
            </div>

            <p>{label.toLocaleString()}원</p>
          </li>
        ))}
      </ul>
    </div>
  );
}
  ```
</details>

<details>
  <summary>애니메이션</summary>

  ```javascript
  const targetRef = useRef(null);
  const titleRef = useRef<HTMLHeadingElement>(null);
  const leftHandRef = useRef<HTMLImageElement>(null);
  const rightHandRef = useRef<HTMLImageElement>(null);

  function addClassShow(tempObject: {
    [key: string]: RefObject<HTMLHeadingElement>;
  }) {
    const key = Object.keys(tempObject)[0];
    const refName = key.replace("Ref", "");
    if (tempObject[key].current) {
      tempObject[key].current.classList.remove(`animate-${refName}Hidden`);
      tempObject[key].current.classList.add(`animate-${refName}Show`);
    }
  }

  function addClassHidden(tempObject: {
    [key: string]: RefObject<HTMLHeadingElement>;
  }) {
    const key = Object.keys(tempObject)[0];
    const refName = key.replace("Ref", "");
    if (tempObject[key].current) {
      tempObject[key].current.classList.remove(`animate-${refName}Show`);
      tempObject[key].current.classList.add(`animate-${refName}Hidden`);
    }
  }

  useEffect(() => {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          addClassShow({ titleRef });
          addClassShow({ leftHandRef });
          addClassShow({ rightHandRef });
        } else {
          addClassHidden({ titleRef });
          addClassHidden({ leftHandRef });
          addClassHidden({ rightHandRef });
        }
      });
    });

    const currentRef = targetRef.current;
    if (currentRef) {
      observer.observe(currentRef);
    }

    return () => {
      if (currentRef) {
        observer.unobserve(currentRef);
      }
    };
  }, []);
  ```
</details>

### Views
<details>
  <summary>리포트 페이지</summary>

  ![리포트 페이지](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Funds/FundReport.png)
</details>