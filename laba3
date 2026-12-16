#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <chrono>
#include <random>
#include <iomanip>
#ifdef _WIN32
#include <windows.h>
#endif

using namespace std;

bool isUpperCh(char c) { return c >= 'A' && c <= 'Z'; }
bool isLowerCh(char c) { return c >= 'a' && c <= 'z'; }
bool isLetterCh(char c) { return isUpperCh(c) || isLowerCh(c); }
bool isDigitCh(char c) { return c >= '0' && c <= '9'; }
bool isSpaceCh(char c) { return c == ' ' || c == '\t' || c == '\r' || c == '\n'; }
bool isWordCh(char c) { return isLetterCh(c) || isDigitCh(c); }
bool isPunctCh(char c) { return !isWordCh(c) && !isSpaceCh(c); }

char toUpperCh(char c) { return isLowerCh(c) ? (char)(c - 'a' + 'A') : c; }
char toLowerCh(char c) { return isUpperCh(c) ? (char)(c - 'A' + 'a') : c; }

int len(const string& s) { return (int)s.length(); }
int maxInt(int a, int b) { return a > b ? a : b; }

vector<string> splitWords(const string& s) {
    vector<string> words;
    string cur;
    for (int i = 0; i < len(s); ++i) {
        if (isWordCh(s[i])) {
            cur += s[i];
        }
        else if (len(cur) > 0) {
            words.push_back(cur);
            cur = "";
        }
    }
    if (len(cur) > 0) words.push_back(cur);
    return words;
}

int compareWords(const string& a, const string& b) {
    int n = len(a), m = len(b);
    int k = 0;
    while (k < n && k < m) {
        char x = toLowerCh(a[k]), y = toLowerCh(b[k]);
        if (x != y) return x < y ? -1 : 1;
        ++k;
    }
    if (n != m) return n < m ? -1 : 1;
    for (k = 0; k < n; ++k) {
        if (a[k] != b[k]) return a[k] < b[k] ? -1 : 1;
    }
    return 0;
}

void sortWords(vector<string>& w) {
    for (int i = 1; i < (int)w.size(); ++i) {
        string key = w[i];
        int j = i - 1;
        while (j >= 0 && compareWords(w[j], key) > 0) {
            w[j + 1] = w[j];
            --j;
        }
        w[j + 1] = key;
    }
}

void printWords(const vector<string>& w) {
    if (w.empty()) { cout << "(нет слов)\n"; return; }
    for (int i = 0; i < (int)w.size(); ++i) {
        if (i > 0) cout << ' ';
        if (len(w[i]) == 0) cout << "<пусто>";
        else cout << w[i];
    }
    cout << '\n';
}

void header(const string& title) {
    cout << title << '\n';
}

string readFromKeyboard() {
    cout << "Введите от 1 до 50 слов (в конце точка):\n";
    string line;
    getline(cin, line);
    return line;
}

bool readFromFile(const string& path, string& out) {
    ifstream f(path);
    if (!f) return false;
    string line;
    out = "";
    while (getline(f, line)) {
        if (len(out) > 0) out += ' ';
        out += line;
    }
    if (len(out) == 0) {
        cout << "Предупреждение: файл пуст.\n";
    }
    return true;
}

bool validateInput(const string& raw) {
    vector<string> w = splitWords(raw);
    if (w.empty()) {
        cout << "Не найдено ни одного слова, попробуйте ещё раз.\n";
        return false;
    }
    if ((int)w.size() > 50) {
        cout << "Слов больше 50 (найдено " << w.size() << "), попробуйте ещё раз.\n";
        return false;
    }
    string longWords;
    int longCount = 0;
    for (int i = 0; i < (int)w.size(); ++i) {
        if (len(w[i]) > 10) {
            if (longCount > 0) longWords += ", ";
            longWords += "\"" + w[i] + "\"";
            ++longCount;
        }
    }
    if (longCount > 0) {
        cout << "Предупреждение: " << longCount
            << " слово(слов) длиннее 10 символов: " << longWords << "\n";
    }
    int last = len(raw) - 1;
    while (last >= 0 && isSpaceCh(raw[last])) --last;
    if (last < 0 || raw[last] != '.') {
        cout << "Предупреждение: после последнего слова нет точки.\n";
    }
    return true;
}

string fixWordCase(const string& w) {
    if (len(w) == 0 || !isLowerCh(w[0])) return w;
    string r;
    r += toUpperCh(w[0]);
    for (int i = 1; i < len(w); ++i) r += toLowerCh(w[i]);
    return r;
}

string editText(const string& s) {
    string res;
    bool pendingSpace = false;
    int n = len(s);
    int i = 0;
    while (i < n) {
        char c = s[i];
        if (isSpaceCh(c)) {
            pendingSpace = true;
            ++i;
        }
        else if (isPunctCh(c)) {
            int j = i;
            while (j < n && isPunctCh(s[j])) ++j;
            bool isEllipsis = (j - i == 3 && s[i] == '.' && s[i + 1] == '.' && s[i + 2] == '.');
            bool noSpaceBefore = (c == '.' || c == ',' || c == '!' || c == '?' ||
                c == ';' || c == ':' || c == ')' || c == ']' ||
                c == '}' || c == '"' || c == '\'');
            if (pendingSpace && len(res) > 0 && !noSpaceBefore) res += ' ';
            if (isEllipsis) res += "...";
            else res += c;
            pendingSpace = false;
            i = j;
        }
        else {
            int j = i;
            string word;
            while (j < n && isWordCh(s[j])) { word += s[j]; ++j; }
            if (pendingSpace && len(res) > 0) res += ' ';
            res += fixWordCase(word);
            pendingSpace = false;
            i = j;
        }
    }
    return res;
}

bool hasDigit(const string& w) {
    for (int i = 0; i < len(w); ++i) if (isDigitCh(w[i])) return true;
    return false;
}

bool hasLetter(const string& w) {
    for (int i = 0; i < len(w); ++i) if (isLetterCh(w[i])) return true;
    return false;
}

bool hasRepeatedLetters(const string& w) {
    int cnt[26];
    for (int i = 0; i < 26; ++i) cnt[i] = 0;
    for (int i = 0; i < len(w); ++i) {
        if (isLetterCh(w[i])) {
            int idx = toLowerCh(w[i]) - 'a';
            if (++cnt[idx] >= 2) return true;
        }
    }
    return false;
}

int firstLetterIndex(const string& w) {
    for (int i = 0; i < len(w); ++i) if (isLetterCh(w[i])) return i;
    return -1;
}

bool firstLetterRepeats(const string& w) {
    int f = firstLetterIndex(w);
    if (f < 0) return false;
    char c = toLowerCh(w[f]);
    for (int i = f + 1; i < len(w); ++i) {
        if (toLowerCh(w[i]) == c) return true;
    }
    return false;
}

void selectionTasks(const vector<string>& words) {
    header("ЗАДАНИЯ НА ВЫБОРКУ СЛОВ");
    int n = (int)words.size();

    cout << "\n3.1. Слова в обратном порядке:\n";
    vector<string> rev;
    for (int i = n - 1; i >= 0; --i) rev.push_back(words[i]);
    printWords(rev);

    cout << "\n3.2. Слова в алфавитном порядке:\n";
    vector<string> sorted = words;
    sortWords(sorted);
    printWords(sorted);

    cout << "\n3.3. Слова без цифр:\n";
    vector<string> r3;
    for (int i = 0; i < n; ++i) if (!hasDigit(words[i])) r3.push_back(words[i]);
    printWords(r3);

    cout << "\n3.4. Слова с одинаковыми буквами:\n";
    vector<string> r4;
    for (int i = 0; i < n; ++i) if (hasRepeatedLetters(words[i])) r4.push_back(words[i]);
    printWords(r4);

    cout << "\n3.5. Слова, где первая буква встречается ещё раз:\n";
    vector<string> r5;
    for (int i = 0; i < n; ++i) if (firstLetterRepeats(words[i])) r5.push_back(words[i]);
    printWords(r5);

    cout << "\n3.6. Сначала только буквы, затем только цифры, затем буквы и цифры:\n";
    vector<string> onlyL, onlyD, mixed;
    for (int i = 0; i < n; ++i) {
        bool l = hasLetter(words[i]), d = hasDigit(words[i]);
        if (l && !d) onlyL.push_back(words[i]);
        else if (!l && d) onlyD.push_back(words[i]);
        else mixed.push_back(words[i]);
    }
    vector<string> all;
    for (int i = 0; i < (int)onlyL.size(); ++i) all.push_back(onlyL[i]);
    for (int i = 0; i < (int)onlyD.size(); ++i) all.push_back(onlyD[i]);
    for (int i = 0; i < (int)mixed.size(); ++i) all.push_back(mixed[i]);
    cout << "Только буквы:  "; printWords(onlyL);
    cout << "Только цифры:  "; printWords(onlyD);
    cout << "Буквы и цифры: "; printWords(mixed);
    cout << "Общий порядок: "; printWords(all);
}

string firstLetterToUpper(const string& w) {
    string r = w;
    int f = firstLetterIndex(r);
    if (f >= 0) r[f] = toUpperCh(r[f]);
    return r;
}

string removeChars(const string& w, const bool removeSet[256]) {
    string r;
    for (int i = 0; i < len(w); ++i) {
        if (!removeSet[(unsigned char)w[i]]) r += w[i];
    }
    return r;
}

string digitsToLetters(const string& w) {
    string r;
    for (int i = 0; i < len(w); ++i) {
        char c = w[i];
        if (c >= '1' && c <= '9') r += (char)('a' + (c - '1'));
        else r += c;
    }
    return r;
}

string digitsToEnd(const string& w) {
    string head, tail;
    for (int i = 0; i < len(w); ++i) {
        if (isDigitCh(w[i])) tail += w[i];
        else head += w[i];
    }
    return head + tail;
}

void printVertical(const vector<string>& w) {
    for (int k = 0; k < (int)w.size(); ++k) {
        for (int i = 0; i < len(w[k]); ++i) cout << w[k][i] << '\n';
        if (k + 1 < (int)w.size()) cout << '\n';
    }
}

void printColumns(const vector<string>& w) {
    int n = (int)w.size();
    int cols = (n <= 20) ? 2 : 3;
    int width = 0;
    for (int i = 0; i < n; ++i) width = maxInt(width, len(w[i]));
    int rows = (n + cols - 1) / cols;
    cout << "(колонок: " << cols << ")\n";
    for (int r = 0; r < rows; ++r) {
        for (int c = 0; c < cols; ++c) {
            int idx = r * cols + c;
            if (idx >= n) break;
            if (c > 0) cout << "    ";
            for (int p = 0; p < width - len(w[idx]); ++p) cout << ' ';
            cout << w[idx];
        }
        cout << '\n';
    }
}

void transformTasks(const vector<string>& words) {
    header("ЗАДАНИЯ НА ПРЕОБРАЗОВАНИЕ СЛОВ");
    int n = (int)words.size();

    cout << "\n4.1. Первая буква каждого слова заглавная:\n";
    vector<string> r1;
    for (int i = 0; i < n; ++i) r1.push_back(firstLetterToUpper(words[i]));
    printWords(r1);

    cout << "\n4.2. Количество символов в каждом слове:\n";
    for (int i = 0; i < n; ++i) cout << words[i] << ": " << len(words[i]) << '\n';

    cout << "\n4.3. Удаление заданных букв и (или) цифр.\n";
    cout << "Введите символы для удаления (например, a5k): ";
    string del;
    getline(cin, del);
    bool removeSet[256];
    for (int i = 0; i < 256; ++i) removeSet[i] = false;
    for (int i = 0; i < len(del); ++i) {
        char c = del[i];
        if (isLetterCh(c)) {
            removeSet[(unsigned char)toLowerCh(c)] = true;
            removeSet[(unsigned char)toUpperCh(c)] = true;
        }
        else if (isDigitCh(c)) {
            removeSet[(unsigned char)c] = true;
        }
    }
    vector<string> r3;
    for (int i = 0; i < n; ++i) r3.push_back(removeChars(words[i], removeSet));
    printWords(r3);

    cout << "\n4.4. Цифры заменены на буквы (1 -> a, 2 -> b, ..., 9 -> i):\n";
    vector<string> r4;
    for (int i = 0; i < n; ++i) r4.push_back(digitsToLetters(words[i]));
    printWords(r4);

    cout << "\n4.5. Цифры перенесены в конец слов:\n";
    vector<string> r5;
    for (int i = 0; i < n; ++i) r5.push_back(digitsToEnd(words[i]));
    printWords(r5);

    cout << "\n4.6. Слова по вертикали (одна буква в строке):\n";
    printVertical(words);

    cout << "\n4.7. Слова в колонках с выравниванием по правой границе:\n";
    printColumns(words);
}

vector<int> linearSearch(const string& t, const string& p) {
    vector<int> res;
    int n = len(t), m = len(p);
    for (int i = 0; i + m <= n; ++i) {
        int j = 0;
        while (j < m && t[i + j] == p[j]) ++j;
        if (j == m) res.push_back(i);
    }
    return res;
}

vector<int> prefixFunction(const string& p) {
    int m = len(p);
    vector<int> pi(m, 0);
    for (int i = 1; i < m; ++i) {
        int k = pi[i - 1];
        while (k > 0 && p[i] != p[k]) k = pi[k - 1];
        if (p[i] == p[k]) ++k;
        pi[i] = k;
    }
    return pi;
}

vector<int> kmpSearch(const string& t, const string& p) {
    vector<int> res;
    int n = len(t), m = len(p);
    if (m == 0) return res;
    vector<int> pi = prefixFunction(p);
    int k = 0;
    for (int i = 0; i < n; ++i) {
        while (k > 0 && t[i] != p[k]) k = pi[k - 1];
        if (t[i] == p[k]) ++k;
        if (k == m) {
            res.push_back(i - m + 1);
            k = pi[k - 1];
        }
    }
    return res;
}

void buildBadChar(const string& p, vector<int>& bad) {
    bad.assign(256, -1);
    for (int i = 0; i < len(p); ++i) bad[(unsigned char)p[i]] = i;
}

void buildGoodSuffix(const string& p, vector<int>& shift) {
    int m = len(p);
    vector<int> bpos(m + 1, 0);
    shift.assign(m + 1, 0);
    int i = m, j = m + 1;
    bpos[i] = j;
    while (i > 0) {
        while (j <= m && p[i - 1] != p[j - 1]) {
            if (shift[j] == 0) shift[j] = j - i;
            j = bpos[j];
        }
        --i;
        --j;
        bpos[i] = j;
    }
    j = bpos[0];
    for (i = 0; i <= m; ++i) {
        if (shift[i] == 0) shift[i] = j;
        if (i == j) j = bpos[j];
    }
}

vector<int> bmSearch(const string& t, const string& p) {
    vector<int> res;
    int n = len(t), m = len(p);
    if (m == 0) return res;
    vector<int> bad, good;
    buildBadChar(p, bad);
    buildGoodSuffix(p, good);
    int s = 0;
    while (s <= n - m) {
        int j = m - 1;
        while (j >= 0 && p[j] == t[s + j]) --j;
        if (j < 0) {
            res.push_back(s);
            s += good[0];
        }
        else {
            int byBad = j - bad[(unsigned char)t[s + j]];
            s += maxInt(good[j + 1], byBad);
        }
    }
    return res;
}

bool sameVectors(const vector<int>& a, const vector<int>& b) {
    if (a.size() != b.size()) return false;
    for (int i = 0; i < (int)a.size(); ++i) if (a[i] != b[i]) return false;
    return true;
}

void printPositions(const vector<int>& v) {
    if (v.empty()) { cout << "вхождений нет\n"; return; }
    for (int i = 0; i < (int)v.size(); ++i) {
        if (i > 0) cout << ", ";
        cout << v[i] + 1;
    }
    cout << " (всего " << v.size() << ")\n";
}

void searchTask(const string& text) {
    header("ПОИСК ПОДСТРОКИ (линейный, КМП, Бойер-Мур)");
    cout << "Текст для поиска: " << text << '\n';
    string pat;
    while (true) {
        cout << "Введите подстроку для поиска: ";
        getline(cin, pat);
        if (len(pat) > 0) break;
        cout << "Подстрока не должна быть пустой.\n";
    }
    vector<int> a = linearSearch(text, pat);
    vector<int> b = kmpSearch(text, pat);
    vector<int> c = bmSearch(text, pat);
    cout << "Позиции нумеруются с 1, регистр учитывается.\n";
    cout << "Линейный поиск: "; printPositions(a);
    cout << "КМП:            "; printPositions(b);
    cout << "Бойер-Мур:      "; printPositions(c);
    if (sameVectors(a, b) && sameVectors(b, c)) cout << "Результаты всех трёх алгоритмов совпадают.\n";
    else cout << "ВНИМАНИЕ: результаты алгоритмов различаются!\n";
}

template <typename F>
double measureUs(F f, int reps, volatile size_t& sink) {
    auto t0 = chrono::steady_clock::now();
    for (int r = 0; r < reps; ++r) {
        vector<int> v = f();
        sink += v.size();
    }
    auto t1 = chrono::steady_clock::now();
    return chrono::duration<double, micro>(t1 - t0).count() / reps;
}

void benchRow(const string& label, const string& text, const string& pat, int reps, volatile size_t& sink) {
    vector<int> a = linearSearch(text, pat);
    vector<int> b = kmpSearch(text, pat);
    vector<int> c = bmSearch(text, pat);
    bool same = sameVectors(a, b) && sameVectors(b, c);
    double t1 = measureUs([&]() { return linearSearch(text, pat); }, reps, sink);
    double t2 = measureUs([&]() { return kmpSearch(text, pat); }, reps, sink);
    double t3 = measureUs([&]() { return bmSearch(text, pat); }, reps, sink);
    cout << left << setw(10) << label << right
        << setw(9) << len(text) << setw(6) << len(pat) << setw(9) << a.size()
        << fixed << setprecision(3)
        << setw(13) << t1 << setw(13) << t2 << setw(13) << t3
        << (same ? "   ok" : "   ERR") << '\n';
}

string makeRandomText(int n, int alphabet, mt19937& rng) {
    string s;
    for (int i = 0; i < n; ++i) s += (char)('a' + (int)(rng() % alphabet));
    return s;
}

string takePart(const string& t, int from, int cnt) {
    string r;
    for (int i = 0; i < cnt; ++i) r += t[from + i];
    return r;
}

string repeatChar(char c, int cnt) {
    string r;
    for (int i = 0; i < cnt; ++i) r += c;
    return r;
}

void benchmarkTask(const string& userText) {
    header("СРАВНЕНИЕ ВРЕМЕНИ РАБОТЫ АЛГОРИТМОВ ПОИСКА");
    cout << "Время в микросекундах (среднее по нескольким прогонам).\n";
    cout << "Колонки: Test, длина текста, длина образца, найдено,\n";
    cout << "время линейного поиска, КМП, Бойера-Мура, совпадение результатов.\n\n";
    cout << left << setw(10) << "Test" << right
        << setw(9) << "Text" << setw(6) << "Pat" << setw(9) << "Found"
        << setw(13) << "Linear,us" << setw(13) << "KMP,us" << setw(13) << "BM,us" << "   check\n";

    volatile size_t sink = 0;
    mt19937 rng(12345);

    vector<string> userWords = splitWords(userText);
    if (!userWords.empty() && len(userWords[0]) >= 2) {
        benchRow("user", userText, userWords[0], 1000, sink);
    }
    else if (len(userText) >= 2) {
        benchRow("user", userText, takePart(userText, 0, 2), 1000, sink);
    }

    int lengths[4] = { 1000, 10000, 100000, 1000000 };
    int repsFor[4] = { 1000, 300, 30, 5 };
    int patLens[3] = { 3, 10, 50 };
    for (int a = 0; a < 4; ++a) {
        string text = makeRandomText(lengths[a], 4, rng);
        for (int b = 0; b < 3; ++b) {
            string pat = takePart(text, lengths[a] / 2, patLens[b]);
            benchRow("random", text, pat, repsFor[a], sink);
        }
    }

    string allA = repeatChar('a', 100000);
    benchRow("worst", allA, repeatChar('a', 50) + "b", 5, sink);
    benchRow("best-BM", allA, repeatChar('b', 50), 30, sink);

    cout << "\n(контрольная сумма: " << sink << ")\n";
    cout << "Выводы по замерам вынесите в отчёт.\n";
}

bool isOpenBr(char c) { return c == '(' || c == '[' || c == '{'; }
bool isCloseBr(char c) { return c == ')' || c == ']' || c == '}'; }
bool brMatch(char o, char c) {
    return (o == '(' && c == ')') || (o == '[' && c == ']') || (o == '{' && c == '}');
}

struct BracketResult {
    bool ok;
    int pos;
    string message;
};

BracketResult checkBrackets(const string& s) {
    vector<char> st;
    vector<int> stPos;
    BracketResult r;
    r.ok = true;
    r.pos = -1;
    r.message = "";
    for (int i = 0; i < len(s); ++i) {
        char c = s[i];
        if (isOpenBr(c)) {
            st.push_back(c);
            stPos.push_back(i);
        }
        else if (isCloseBr(c)) {
            if (st.empty()) {
                r.ok = false;
                r.pos = i;
                r.message = string("лишняя закрывающая скобка '") + c + "'";
                return r;
            }
            char o = st.back();
            if (!brMatch(o, c)) {
                r.ok = false;
                r.pos = i;
                r.message = string("скобка '") + o + "' (позиция " + to_string(stPos.back() + 1)
                    + ") закрыта скобкой '" + c + "'";
                return r;
            }
            st.pop_back();
            stPos.pop_back();
        }
    }
    if (!st.empty()) {
        r.ok = false;
        r.pos = stPos.back();
        r.message = string("не закрыта скобка '") + st.back() + "'";
    }
    return r;
}

void showBracketCheck(const string& s) {
    BracketResult r = checkBrackets(s);
    cout << "Строка: " << s << '\n';
    if (r.ok) {
        cout << "Результат: скобки расставлены корректно.\n";
    }
    else {
        cout << "Результат: ОШИБКА, позиция " << r.pos + 1 << ": " << r.message << '\n';
        cout << "         ";
        for (int i = 0; i < r.pos; ++i) cout << ' ';
        cout << "^\n";
    }
}

void individualTask() {
    header("ИНДИВИДУАЛЬНОЕ ЗАДАНИЕ 12: проверка корректности скобок ()[]{}");
    cout << "Демонстрация на готовых примерах:\n\n";
    vector<string> demo = {
        "()", "([]{})", "{[()()]}", "a(b[c]d)e",
        "([)]", "((", "())", "}{", ""
    };
    for (int i = 0; i < (int)demo.size(); ++i) {
        showBracketCheck(demo[i]);
        cout << '\n';
    }
    cout << "Теперь ваша строка (пустая строка завершает проверку):\n";
    while (true) {
        cout << "> ";
        string s;
        if (!getline(cin, s)) break;
        if (len(s) == 0) break;
        showBracketCheck(s);
        cout << '\n';
    }
}

int main() {
#ifdef _WIN32
    SetConsoleOutputCP(CP_UTF8);
    SetConsoleCP(CP_UTF8);
#endif

    header("ОСНОВНАЯ ЧАСТЬ. 1. ВВОД ПОСЛЕДОВАТЕЛЬНОСТИ");
    string raw;
    while (true) {
        cout << "Способ ввода: 1 с клавиатуры, 2 из файла. Ваш выбор: ";
        string ch;
        getline(cin, ch);
        if (len(ch) > 0 && ch[0] == '1') {
            raw = readFromKeyboard();
        }
        else if (len(ch) > 0 && ch[0] == '2') {
            cout << "Путь к файлу: ";
            string path;
            getline(cin, path);
            if (!readFromFile(path, raw)) {
                cout << "Не удалось открыть файл.\n";
                continue;
            }
        }
        else {
            cout << "Нужно ввести 1 или 2.\n";
            continue;
        }
        if (validateInput(raw)) break;
    }

    header("2. РЕДАКТИРОВАНИЕ ВХОДНОГО ТЕКСТА");
    cout << "Было:  " << raw << '\n';
    string text = editText(raw);
    cout << "Стало: " << text << '\n';

    vector<string> words = splitWords(text);
    cout << "\nСлов в последовательности: " << words.size() << '\n';
    printWords(words);

    selectionTasks(words);
    transformTasks(words);
    searchTask(text);
    benchmarkTask(text);
    individualTask();

    cout << "\nГотово. Нажмите Enter для выхода.";
    string tmp;
    getline(cin, tmp);
    return 0;
}
