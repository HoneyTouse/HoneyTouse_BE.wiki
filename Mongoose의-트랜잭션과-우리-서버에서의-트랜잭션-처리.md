> ### [MongoDB의 트랜잭션](https://github.com/HoneyTouse/HoneyTouse_BE/wiki/Mongoose%EC%9D%98-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98%EA%B3%BC-%EC%9A%B0%EB%A6%AC-%EC%84%9C%EB%B2%84%EC%97%90%EC%84%9C%EC%9D%98-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%B2%98%EB%A6%AC#mongodb%EC%9D%98-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98transaction)
> - 트랜잭션과 ACID
> - MongoDB의 트랜잭션
> ### [우리 서버에서의 트랜잭션 처리](https://github.com/HoneyTouse/HoneyTouse_BE/wiki/Mongoose%EC%9D%98-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98%EA%B3%BC-%EC%9A%B0%EB%A6%AC-%EC%84%9C%EB%B2%84%EC%97%90%EC%84%9C%EC%9D%98-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%B2%98%EB%A6%AC#%EC%9A%B0%EB%A6%AC-%EC%84%9C%EB%B2%84%EC%97%90%EC%84%9C%EC%9D%98-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%B2%98%EB%A6%AC-1)
> 1. misc 폴더 안에 transactionUtils.js 모듈 생성
> 2. 해당 모듈에 대한 테스트를 jest로 작성
> 3. Service 모듈의 일부 메서드에 withTransaction 적용

------

# MongoDB의 트랜잭션(Transaction)

## 트랜잭션(Transaction)
- 데이터베이스의 상태를 변경하기 위해 수행하는 **더 이상 쪼갤 수 없는 하나의 작업 단위**
- **데이터에 대한 하나의 논리적 실행단계**
- 트랜잭션 내에서 여러 작업을 캡슐화함으로써 데이터베이스는 **ACID 원칙을 준수**함.

## **ACID**
- ACID는 데이터베이스 내에서 일어나는 하나의 트랜잭션(transaction)의 안전성을 보장하기 위해 필요한 성질

| 항목         | 내용                |
|--------------|---------------------|
| <b>원자성 <br> (Atomicity)</b>   | • 트랜잭션과 관련된 작업들이 부분적으로 실행되다가 중단되지 않는 것을 보장하는 능력 <br> ex. 자금 이체는 성공할 수도 실패할 수도 있지만 보내는 쪽에서 돈을 빼 오는 작업만 성공하고 받는 쪽에 돈을 넣는 작업을 실패해서는 안 된다.  |
| <b>일관성 <br> 정합성 <br> (Consistency)</b>   | • 트랜잭션 처리 전과 처리 후 데이터 모순이 없는 상태를 유지하는 것 <br> • 무결성 제약이 모든 계좌는 잔고가 있어야 한다면 이를 위반하는 트랜잭션은 중단된다.              |
| <b>고립성 <br> 격리 <br> (Isolation)</b>  | • 트랜잭션을 수행 시 다른 트랜잭션의 연산 작업이 끼어들지 못하도록 보장하는 것 <br> • 트랜잭션 밖에 있는 어떤 연산도 중간 단계의 데이터를 볼 수 없으며, 트랜잭션 실행내역은 연속적이어야 함.              |
| <b>영속성 <br> 지속성 <br>(Durability)</b>    | • 성공적으로 수행된 트랜잭션은 영원히 반영되어야 함을 의미함. <br> • 시스템 문제, DB 일관성 체크 등을 하더라도 유지되어야 함을 의미함.         |

## **Mongoose의 트랜잭션 처리**

- 관계형 데이터베이스에서 트랜잭션은 데이터베이스 작업의 일관성과 신뢰성을 유지하는 성질임.
- MongoDB는 NoSQL 데이터베이스임에도 불구하고 원자성을 유지하는 매커니즘이 있음.
- MongoDB 4.0 버전부터 지원되는 <b>multi-document ACID 트랜잭션</b>은 여러 다큐먼트에 대해 하나의 트랜잭션으로 묶어서 처리할 수 있는 기능임.
- 이를 사용하면 트랜잭션 내에서 여러 작업을 수행하고, 롤백 또는 커밋을 할 수 있음.

- 관련 메서드
  - <b>`client.startSession()`</b> : 트랜잭션 세션을 시작, 여러 데이터베이스 작업을 묶어서 트랜잭션으로 실행하기 위해 필요함.
  - <b>`session.withTransaction()`</b> : 트랜잭션 내에서 여러 작업을 실행함.
  - <b>`session.abortTransaction()`</b> : 트랜잭션 내에서 오류가 발생하면 롤백, 대부분의 경우 트랜잭션이 실패하면 자동으로 롤백됨.
  - <b>`session.endSession()`</b> : 트랜잭션 완료된 후 호출하여 세션을 종료함.

## **효과**
- 동시 작업과 관련된 시나리오에서 데이터 불일치에 대한 보호 장치 역할을 함.
- 이는 관련 작업이 하나의 응집력 있는 작업 단위로 처리되어 **데이터 무결성을 유지**하고 **충돌이나 불일치의 위험을 최소화**하도록 보장함.

***

# **우리 서버에서의 트랜잭션 처리**

## 1. misc 폴더 안에 transactionUtils.js 모듈 생성
* withTransaction 함수는 Mongoose를 사용하여 데이터베이스 트랜잭션을 관리하는 유틸리티 함수임.
* 주어진 비동기 함수를 실행하면서 트랜잭션을 시작하고, 함수가 **성공적으로 완료**되면 트랜잭션을 **커밋**함.
* 만약 함수 실행 중 **에러**가 발생하면 트랜잭션을 **롤백**하고, 원래의 에러 정보를 포함한 새로운 **에러**를 던짐.
* 이 함수는 트랜잭션 관리의 일관성을 유지함.
<details>
<summary>트랜잭션 모듈 - src/transactionUtils.js</summary>

```
const mongoose = require('mongoose');
const logger = require('./logger');

async function withTransaction(fn) {
  // 세로운 세션 시작 후 트랜잭션 시작
  const session = await mongoose.startSession();
  session.startTransaction();

  try {
    logger.info('Starting transaction...');

    const result = await fn(session);

    // 트랜잭션 커밋
    await session.commitTransaction();
    logger.info('Transaction committed successfully');
    return result;
  } catch (error) {
    // 에러 발생 시 트랜잭션 롤백
    await session.abortTransaction();

    // 새로운 에러 객체 생성 후 로그 출력
    const enhancedError = new Error(`Transaction failed: ${error.message}`);
    enhancedError.originalError = error;
    enhancedError.stack = error.stack;

    logger.error(
      { err: enhancedError },
      'Transaction error occurred during the process',
    );

    // 오류 던지기
    throw enhancedError;
  } finally {
    // 세션 종료
    session.endSession();
    logger.info('Transaction Ended');
  }
}

module.exports = withTransaction;

```
</details>

<br>

## 2. 해당 모듈에 대한 테스트를 jest로 작성
- MongoDB 메모리 서버와 User 모델을 사용하여 트랜잭션이 정상적으로 커밋 및 롤백되는지, 오류 발생 시 로그가 적절히 기록되는지 확인하는 테스트를 작성함.
- jest의 모킹 기능을 활용해 데이터베이스와 로그를 시뮬레이션함.
- MongoDB 메모리 서버(MongoDB Memory Server) : 실제 MongoDB 데이터베이스 서버를 실행하지 않고, 메모리 내에서 MongoDB 서버 인스턴스를 생성하여 테스트 환경에서 사용할 수 있도록 도와줌.
<details>
<summary>트랜잭션 테스트 모듈 - src/transactionUtils.test.js</summary>

```
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');
const User = require('../data-access/model');
const withTransaction = require('./transactionUtils');
const logger = require('../settings/logger');

// User 모델 모킹
jest.mock('../data-access/model', () => {
  const mockUser = jest.fn().mockImplementation((data) => ({
    ...data,
    save: jest.fn().mockResolvedValue(data),
  }));

  mockUser.findOne = jest.fn();
  mockUser.deleteMany = jest.fn();

  return mockUser;
});

let mongoServer;

// 테스트 전 MongoDB 메모리 시작
beforeAll(async () => {
  mongoServer = await MongoMemoryServer.create();
  const mongoUri = mongoServer.getUri();
  await mongoose.connect(mongoUri);
});

// 테스트 후 MongoDB 연결 종료
afterAll(async () => {
  await mongoose.connection.dropDatabase();
  await mongoose.connection.close();
  await mongoServer.stop();
});

beforeEach(async () => {
  // 각 테스트 전 User 모델 초기화
  User.mockClear();
  User.findOne.mockClear();
  User.deleteMany.mockClear();
});

afterEach(() => {
  const loggerInfoSpy = jest.spyOn(logger, 'info');
  expect(loggerInfoSpy).toHaveBeenCalledWith('Transaction Ended');
});

describe('withTransaction', () => {
  it('작업이 성공적으로 완료되면 트랜잭션을 커밋해야 한다', async () => {
    const loggerInfoSpy = jest.spyOn(logger, 'info');

    await withTransaction(async (session) => {
      const user = new User({
        name: 'Honey Touse',
        email: 'honeytouse@example.com',
      });
      return await user.save({ session });
    });

    // 모킹된 findOne 메서드 설정
    User.findOne.mockResolvedValue({
      name: 'Honey Touse',
      email: 'honeytouse@example.com',
    });

    const user = await User.findOne({ email: 'honeytouse@example.com' });
    expect(user).not.toBeNull();
    expect(user.name).toBe('Honey Touse');
    expect(user.email).toBe('honeytouse@example.com');
  });

  it('오류가 발생하면 트랜잭션을 롤백해서 실패한 작업을 초기화한다', async () => {
    const loggerInfoSpy = jest.spyOn(logger, 'info');

    User.findOne.mockResolvedValue(null);

    try {
      await withTransaction(async (session) => {
        const user = new User({
          name: 'honey bee',
          email: 'honeybee@example.com',
        });
        await user.save({ session });

        throw new Error('트랜잭션 진행 중 오류 발생');
      });
    } catch (error) {
      const user = await User.findOne({ name: 'honey bee' });
      expect(user).toBeNull();
    } 
  });

  it('트랜잭션 중 오류를 올바르게 처리하여 로그로 남긴다', async () => {
    const loggerInfoSpy = jest.spyOn(logger, 'info');
    const loggerErrorSpy = jest.spyOn(logger, 'error');

    try {
      await withTransaction(async (session) => {
        const user = new User({
          name: 'honey money',
          email: 'moneyhoney@example.com',
        });
        await user.save({ session });

        throw new Error('트랜잭션 진행 중 오류 발생');
      });
    } catch (error) {
      expect(error.message).toMatch(/Transaction failed/);
    } 

    expect(loggerErrorSpy).toHaveBeenCalledWith(
      expect.objectContaining({
        err: expect.objectContaining({
          message: expect.stringContaining('Transaction failed'),
        }),
      }),
      'Transaction error occurred during the process',
    );
  });
});
```
</details>
<details>
<summary>트랜잭션 모듈 테스트 결과</summary>

![트랜잭션유틸테스트](https://github.com/user-attachments/assets/5eb1486e-5035-4795-9bca-e5f08f3301e3)

</details>

<br>


## 3. Service 모듈에 withTransaction 적용
- 서비스 함수들 중 단일 메서드가 **두 개 이상의 작업을 동시에 처리**하는 **데이터 생성 및 수정 작업**에 적용됨. <br>
(ex. productService의 생성과 수정 작업은 옵션과 상품 데이터의 작업이 동시에 이루어짐)

<details>
<summary>적용 예시 (service/productService.js)</summary>

```
 // 상품 수정
  async updateProduct(
    id,
    { name, categoryId, brand, price, image, options, description },
  ) {
    return withTransaction(async (session) => {
      const product = await productDAO.findById(id);
      if (product === null) {
        throw new AppError(
          commonErrors.resourceNotFoundError,
          '해당 상품이 존재하지 않습니다.',
          404,
        );
      }

      const updatedOption = await optionDAO.updateById(product.options, {
        name: options.name,
        values: options.values,
      }); // product.options는 options collection의 ID임

      if (updatedOption === null) {
        throw new AppError(
          commonErrors.resourceNotFoundError,
          '해당 상품 또는 옵션이 존재하지 않습니다.',
          404,
        );
      }

      const updatedProduct = await productDAO.updateById(
        id,
        {
          name,
          categoryId,
          brand,
          price,
          image,
          description,
        },
        { session },
      );

      return updatedProduct;
    });
  }
```
</details>

***

# 참고 링크
- https://mongoosejs.com/docs/transactions.html
- https://ko.wikipedia.org/wiki/ACID